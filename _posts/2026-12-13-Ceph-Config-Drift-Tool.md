---
layout: post
title: "Ceph에 설정한 값을 OSD가 그대로 쓰는가"
summary: "복구 설정 하나를 100으로 두었는데 OSD 세 개가 모두 1을 쓰고 있었다. Ceph에 설정한 값과 실행 중인 OSD가 쓰는 값을 비교하는 도구 ceph-drift를 Go로 만들었다."
author: dps0340
date: '2026-12-13 12:00:00 +0900'
category: ['learning']
thumbnail: /assets/img/posts/default.png
keywords: devops, ceph, rook, mclock, configuration, drift, go
usemathjax: false
permalink: /blog/Ceph-Config-Drift-Tool
---


Contents
--------
1. Introduction
2. OSD는 설정값을 어디서 읽는가
3. ceph-drift는 무엇을 검사하는가
4. Rook의 툴박스 파드에서 실행하기
5. 처음 돌려 보니 어떤 값이 달랐는가
6. 어긋난 값이 성능을 바꾸는가
7. 설정에서 지운 상한을 어떻게 찾는가
8. 일부러 어긋나게 하면 찾아내는가
9. 새로 만든 클러스터에서는 어떻게 나오는가
10. 검사의 한계
11. Conclusion
12. References



## Introduction
[앞 글](/blog/Ceph-Backfill-And-Client-Starvation)에서는 풀의 복제본 수를 늘리고 Ceph가 복제본을 더 만드는 데 걸린 시간을 쟀다. 이 작업을 백필이라고 한다.

Ceph에서 데이터를 저장하는 데몬을 OSD라고 한다. 시험 클러스터의 OSD는 mClock이라는 스케줄러로 요청을 처리할 순서를 정한다.

mClock으로 복구에 상한을 뒀을 때 백필은 1620초 걸렸다. 상한을 지우고 OSD마다 물어보니 모두 상한이 없다고 했다. 그런데 백필은 1599초 걸렸다. OSD를 하나씩 재시작한 뒤에는 500초 만에 끝났다.

시험하는 동안 내가 생각한 값과 OSD가 쓰는 값이 세 번 달랐다.

* 설정에서 지운 복구 상한이 mClock에 남아 있었다.
* `ceph config set`으로 값을 바꿔도 OSD는 Rook이 설정 파일에 넣은 값을 썼다.
* 예전에 복구를 빨리 끝내려고 `osd_max_backfills`를 64로, `osd_recovery_max_active`를 200으로 올려 둔 두 줄이 그 파일에 남아 있었다.

`ceph config dump`와 `ceph config get`만 봐서는 셋 다 알 수 없었다. 그래서 클러스터에 설정한 값과 각 OSD가 쓰는 값을 비교하는 작은 도구 [ceph-drift](https://github.com/DPS0340/ceph-benchmark/tree/main/tools/ceph-drift)를 Go로 만들었다.

## OSD는 설정값을 어디서 읽는가
Ceph 모니터(mon)는 설정을 데이터베이스에 저장한다. `ceph config dump`는 이 데이터베이스의 내용을 보여 준다. 그중 특정 OSD에 설정한 값을 보려면 `ceph config get`으로 묻는다.

같은 항목을 OSD의 설정 파일(`ceph.conf`)에도 적어 두면 파일의 값이 우선한다. Rook은 이 파일에 넣을 설정을 `rook-config-override`라는 ConfigMap에 담아 둔다. 그중 `config`에 적은 내용이 `ceph.conf`에 들어간다. OSD는 시작할 때 이 파일을 읽는다.

그러면 어느 쪽 값을 썼는지 어떻게 아는가?

```
ceph config get osd.0 osd_recovery_max_single_start
ceph config show osd.0
```

`ceph config show osd.N`은 실행 중인 OSD가 쓰는 값과 그 출처(`source`)를 함께 보여 준다. `N`은 OSD 번호이다. 파일에서 읽었으면 `file`, 데몬의 명령행이나 환경 변수에서 왔으면 각각 `cmdline`, `env`이다.

실행 중에 값을 덮어쓰면 `override`로 나온다. 운영자가 `ceph tell`로 바꾼 값도, mClock이 스스로 바꾼 값도 여기에 들어간다.

## ceph-drift는 무엇을 검사하는가
`ceph-drift`는 `ceph config dump`로 mon의 설정을 읽고 `ceph osd ls`와 `ceph versions`로 OSD 목록과 버전을 읽는다. 이어서 OSD마다 `ceph config show osd.N`으로 설정을, `ceph tell osd.N dump_op_pq_state`로 요청이 기다리는 큐의 상태를 읽는다. 클러스터에는 아무것도 쓰지 않는다.

mon에 같은 항목이 여럿 있으면 `osd.N`, `osd`, `global` 순으로 먼저 나오는 값을 고른다. 이 값을 `declared`, OSD가 쓰는 값을 `used`라고 표시한다.

mClock은 클라이언트 요청과 복구 요청 등을 나눠 처리한다. 이렇게 나눈 요청의 종류를 클래스라고 한다. 클래스마다 처리량의 상한 등을 정하는 항목이 서비스 품질(QoS) 설정이다. 이 설정을 묶어 둔 것이 프로파일이다. 값을 직접 정할 때는 `custom` 프로파일을 쓴다.

| 검사 | 수준 | 무엇을 찾는가 |
|---|---|---|
| `stale-scheduler-limit` | 오류 | 상한이 없는 클래스의 요청이 상한에 걸려 기다리고 있다. |
| `local-overrides-mon` | 경고 | OSD가 mon에 설정한 값과 다른 값을 파일, 명령행, 환경 변수에서 읽었거나 실행 중에 덮어썼다. |
| `mclock-forces-sleep` | 경고 | mon에 대기 시간(`sleep`)을 설정했는데 mClock이 0으로 바꿨다. |
| `qos-key-ignored` | 경고 | 프로파일이 `custom`이 아닌데 mon에 QoS 항목을 설정했다. OSD가 이 항목을 무시하고 지운다. |
| `mon-not-applied` | 경고 | mon에 설정한 값을 OSD가 쓰지 않는다. 재시작해야 바뀌는 항목이 한 예이다. |
| `runtime-only` | 경고 | `ceph tell`이나 `injectargs`로 실행 중에 바꾼 값이다. 재시작하면 사라진다. |
| `outside-mon` | 참고 | OSD가 파일에서 읽은 값이 `ceph config dump`에 보이지 않는다. |
| `mclock-ignores` | 참고 | mClock이 관리하는 복구 항목에 기본값과 다른 값을 설정했다. |

## Rook의 툴박스 파드에서 실행하기
`ceph-benchmark`의 `tools/ceph-drift` 디렉터리에서 리눅스 amd64용 실행 파일을 만든다. 아래는 Rook을 `rook-ceph` 네임스페이스에 설치한 경우이다.

```
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o ceph-drift .
kubectl -n rook-ceph get pods
```

Go가 없으면 [릴리스 페이지](https://github.com/DPS0340/ceph-benchmark/releases/tag/ceph-drift-v0.1.0)에서 미리 만든 `ceph-drift-linux-amd64`나 `ceph-drift-linux-arm64`를 받아 `ceph-drift`로 이름을 바꿔 쓴다.

목록에서 `ceph` 명령을 쓸 수 있는 툴박스 파드의 이름을 찾아 아래의 `toolbox`에 넣는다.

```
toolbox='<툴박스 파드 이름>'
kubectl -n rook-ceph cp ./ceph-drift "${toolbox}:/tmp/ceph-drift"
kubectl -n rook-ceph exec "$toolbox" -- /tmp/ceph-drift
```

결과를 JSON으로 보려면 `-json`을 붙인다. 큐를 읽지 않으려면 `-no-pq`를 붙인다. `-save`로 각 명령의 출력을 저장해 두면 나중에 `-from`으로 같은 자료를 다시 검사할 수 있다.

```
kubectl -n rook-ceph exec "$toolbox" -- /tmp/ceph-drift -save /tmp/out/
kubectl -n rook-ceph exec "$toolbox" -- /tmp/ceph-drift -from /tmp/out/
```

종료 코드는 경고와 오류가 없으면 0, 오류 없이 경고가 있으면 1, 오류가 있으면 2이다. 검사에 필요한 설정이나 OSD 목록을 읽지 못하면 3이다.

## 처음 돌려 보니 어떤 값이 달랐는가
12월 13일에 앞 글의 시험 클러스터에서 돌렸다. Ceph 20.2.4이고 OSD는 세 개이다. 따로 부하를 걸지 않았다.

처음 만든 버전은 경고를 63건 냈다. 대부분 데몬이 시작할 때 스스로 정한 값이거나 mClock이 내부에서 바꾼 값이었다. 그래서 `daemonize` 같은 시작 옵션을 걸러 냈다. mClock이 대기 시간을 0으로 바꾼 경우에는 mon에 그와 다른 값을 설정해 뒀을 때만 경고하도록 했다.

그렇게 걸러 낸 결과이다.

```
0 errors, 6 warnings, 12 notes
```

경고는 여섯 건인데 설정은 두 가지였다. OSD 세 개에서 똑같은 경고가 두 건씩 나왔다. `osd.0`의 출력에서 값과 출처만 추렸다.

```
warn  osd.0 local-overrides-mon osd_recovery_max_single_start
      declared: 100
      used:     1 (source file)
warn  osd.0 mclock-forces-sleep osd_recovery_sleep
      declared: 0.100000
      used:     0.000000 (source override)
```

`osd_recovery_max_single_start`는 mon에 100으로 설정해 뒀다. OSD가 읽은 값은 1이었다. 출처가 `file`이다. Rook의 `rook-config-override` ConfigMap에서 온 1이 우선했다.

`ceph-drift`는 ConfigMap을 직접 읽지 않는다. Rook이 파일에 넣은 내용은 다음 명령으로 확인한다.

```
kubectl -n rook-ceph get configmap rook-config-override -o yaml
```

`osd_recovery_sleep`은 mon에 0.1로 설정해 뒀다. OSD가 쓴 값은 0이었다. 이번에는 출처가 `override`이다. mClock이 복구 대기 시간을 0으로 덮어썼다.

참고로 나온 12건도 OSD마다 같았다. 각 OSD가 파일에서 읽은 `osd_backfill_retry_interval`, `osd_client_op_priority`, `osd_recovery_op_priority`가 `ceph config dump`에 없었다.

나머지 한 항목은 `osd_recovery_max_active`였다. mon의 값도 OSD의 값도 1이었다. 두 값이 같은데도 왜 표시했을까? `osd_mclock_override_recovery_settings`가 `false`여서 이 항목을 mClock이 관리하기 때문이다.

## 어긋난 값이 성능을 바꾸는가
OSD가 파일에서 읽은 1 대신 mon에 설정한 100을 쓰면 클라이언트의 읽기 속도와 백필 시간이 얼마나 달라지는지 쟀다.

같은 시험 클러스터(Ceph 20.2.4)에서 mClock 프로파일을 `balanced`로 뒀다. 매번 실행 중인 OSD마다 `osd_recovery_max_single_start`를 1이나 100으로 설정했다. 이어서 시험용 풀 `bench-mclock`의 복제본 수를 2에서 3으로 늘려 백필을 시작했다. 시험이 한 번 끝날 때마다 복제본 수를 다시 2로 줄였다.

`fio`로 읽기와 쓰기를 70 대 30으로 섞었다(`randrw`). 블록 크기는 `4k`, `iodepth`는 32로 뒀다. 목표는 초당 읽기 1400번과 쓰기 600번이었다. 처음 15초 동안 부하를 올린 뒤 120초 동안 쟀다.

실험 X에서는 1로 세 번 돌린 뒤 100으로 세 번 돌렸다. 실험 X2에서는 두 값이 앞뒤에 고르게 오도록 `100 1 1 100 100 1 1 100` 순서로 돌렸다.

설정값별로 [실행 결과](https://github.com/DPS0340/ceph-benchmark/blob/main/results/stage-x.txt)의 평균을 냈다. 괄호 안의 비율은 초당 읽기 횟수를 목표인 1400으로 나눈 값이다.

| 단계 | 값마다 실행 수 | 1일 때 읽기/s | 1일 때 백필 | 100일 때 읽기/s | 100일 때 백필 |
|---|---|---|---|---|---|
| X | 3번 | 1273 (91%) | 507초 | 1085 (78%) | 536초 |
| X2 | 4번 | 1244 | 493초 | 1180 | 499초 |
| 합계 | 7번 | 1256 (90%) | 499초 | 1139 (81%) | 515초 |

실행 순서를 바꾸니 초당 읽기 횟수의 차이가 188번에서 64번으로 줄었다. X에서 난 차이의 일부는 실행 순서 때문으로 보인다.

두 실험을 합치면 1일 때 초당 117번 더 읽었다. 실행 결과를 일곱 개씩 두 묶음으로 나누는 3432가지 경우를 모두 따져 순열 검정을 했다. `p = 0.10`으로 유의 수준 5%에서 통계적으로 유의한 차이는 없었다.

실험 X에서 `osd.1`의 BlueStore가 작업이 느리다고 두 번 경고했다. 두 번 다 100일 때였다. X2에서는 1일 때(X2-3)와 100일 때(X2-5) 한 번씩 경고했다. 두 실험에서 재시작하거나 비정상 종료한 OSD는 없었다.

파일의 1이 mon에 설정한 100을 가렸다. 운영자가 mon의 데이터베이스만 봐서는 OSD가 1을 쓰는 줄 알 수 없었다. 이 클러스터에서 100 대신 1을 썼을 때 성능 손실은 작거나 없었다.

그런데 다음에 볼 mClock의 복구 상한이 남아 있을 때는 백필이 1599초 걸렸다. 어떤 값이 어긋났느냐에 따라 성능에 미치는 영향이 크게 달랐다. `ceph-drift`는 어떤 값이 어긋났는지만 알려 준다.

## 설정에서 지운 상한을 어떻게 찾는가
앞에서 백필이 1599초 걸렸을 때는 OSD에 물어봐도 복구 상한이 0이라고 했다. 0은 상한이 없다는 뜻이다. 이때는 설정값을 아무리 비교해도 차이가 나지 않는다.

그래서 백필 도중에 OSD의 큐를 들여다본다.

```
ceph tell osd.0 dump_op_pq_state
```

`top_req`는 큐 맨 앞에서 기다리는 요청이다. 여기서 클래스 번호(`class_id`)와 그 요청에 붙은 상한 태그(`l`)를 읽는다. 상한 태그가 0보다 크면 그 요청은 상한에 걸려 기다리고 있다.

이전 요청의 태그(`prev_tag`)를 보면 안 되는 이유가 있다. 상한이 없는 요청이 들어오면 mClock은 그 요청의 상한 태그를 `prev_tag`에 저장하지 않는다. 그래서 상한이 풀린 뒤에도 예전 태그가 남는다.

Ceph 20.2.4에서 두 설정을 지우는 순서를 바꿔 봤다(실험 V). 매번 `osd_mclock_profile`을 `custom`으로, 복구 상한(`osd_mclock_scheduler_background_recovery_lim`)을 0.1로 뒀다가 둘 다 지웠다. 그 뒤 백필을 시작하고 30초와 60초에 OSD 세 개의 큐를 읽었다. 표의 각 줄은 여섯 번 읽은 결과를 합친 것이다.

| 두 설정을 지운 순서 | 대기 중인 복구 요청 | 그중 상한 태그가 붙은 요청 |
|---|---|---|
| 상한을 먼저 지우고 프로파일을 지움 | 0개 | 0개 |
| 프로파일을 먼저 지우고 상한을 지움 | 35개 | 35개 |

상한을 먼저 지우면 프로파일이 아직 `custom`이므로 mClock이 값을 다시 읽는다. 이때 상한이 풀린다.

프로파일을 먼저 지우면 `balanced`로 돌아가면서 아직 남아 있는 0.1을 다시 읽는다. 이어서 상한을 지울 때는 이미 `balanced`이므로 mClock이 값을 다시 읽지 않는다. 그래서 스케줄러에 0.1이 남았다.

`ceph-drift`는 내장 프로파일이면 그 프로파일의 클래스별 상한을 본다. `custom`이면 OSD가 보고한 해당 클래스의 상한을 본다. 가령 `balanced`에서 복구 클래스의 상한은 0이다. 그런데도 대기 중인 복구 요청의 `top_req`에 0보다 큰 상한 태그가 있으면 `stale-scheduler-limit` 오류를 낸다.

이 동작은 [Ceph 트래커 84391](https://tracker.ceph.com/issues/84391)로 보고했다. Ceph 20.2 계열을 고치는 [풀 리퀘스트 75242](https://github.com/ceph/ceph/pull/75242)도 올렸다. 뒤에서 보듯 새로 만든 19.2.7 클러스터에서도 같은 일이 생겨서, 19.2 계열을 고치는 [풀 리퀘스트 75320](https://github.com/ceph/ceph/pull/75320)도 올렸다.

## 일부러 어긋나게 하면 찾아내는가
12월 13일에 같은 시험 클러스터(Ceph 20.2.4, OSD 세 개)에서 mClock 프로파일을 `balanced`로 두고 시작했다. 설정을 하나씩 일부러 어긋나게 했다. `ceph-drift`를 돌린 뒤 설정을 원래대로 돌려놓았다. 각 경우를 세 번씩 되풀이했다.

처음 돌렸을 때 나온 18건(경고 6건, 참고 12건)과 비교했다. 새로 나온 결과에 내가 바꾼 항목과 기대한 검사 이름이 함께 나와야 찾은 것으로 셌다. 그 밖에 새로 나온 것은 오탐으로 셌다.

먼저 부하를 걸지 않고 `osd.0`의 설정을 바꿔 가며 `ceph-drift -no-pq`를 돌렸다. C2, F2, F3에서 바꾼 항목은 `osd_op_complaint_time`이다. 실행 중인 OSD의 값은 `ceph tell osd.0 config set`으로 바꿨다.

백필을 할 때는 실험 V처럼 프로파일을 `custom`으로, 복구 상한을 0.1로 뒀다가 둘 다 지웠다. C3에서는 상한을 먼저 지웠다. F8에서는 프로파일을 먼저 지웠다. C3 다음에 F8을 하는 순서로 세 번 되풀이했다.

매번 `bench-mclock`의 복제본 수를 2에서 3으로 늘렸다. 백필을 시작하고 30초와 60초에 `ceph-drift`를 돌렸다. 그래서 C3과 F8은 각각 여섯 번씩 검사했다.

아래는 [실행 결과](https://github.com/DPS0340/ceph-benchmark/blob/main/results/eval-drift-1.txt)이다.

| 경우 | 넣은 어긋남 | 기대한 검사 | 결과 |
|---|---|---|---|
| C1 | 아무것도 바꾸지 않았다. | 없음 | 3번 모두 새로 나온 항목이 없었다. |
| C2 | OSD가 쓰던 값과 같은 30을 mon에 설정했다. | 없음 | 3번 모두 새로 나온 항목이 없었다. |
| F2 | 실행 중인 OSD의 값만 31로 바꿨다. | `runtime-only` | 3번 모두 찾았다. |
| F3 | mon에는 32를, 실행 중인 OSD에는 31을 설정했다. | `local-overrides-mon` | 3번 모두 찾았다. |
| F4 | mon에 `osd_op_num_shards_hdd`를 6으로 설정했다. 재시작해야 바뀌는데 OSD를 재시작하지 않았다. | `mon-not-applied` | 3번 모두 찾았다. |
| C3 | 복구 상한을 먼저 지웠다. | 없음 | 6번 모두 오류가 없었다. |
| F8 | 프로파일을 먼저 지워 복구 상한이 남았다. | `stale-scheduler-limit` | 6번 모두 찾았다. |

F8에서는 여섯 번 모두 오류가 났다. OSD별로 보면 큐를 읽은 18번 중 9번만 오류가 났다. 어느 OSD에서 오류가 났는지는 읽을 때마다 달랐다. 오류가 날 때마다 큐에서 기다리던 복구 요청 하나에 상한 태그가 붙어 있었다. 처음에는 이것을 7개로 적었다. 덤프가 같은 요청을 여러 번 되풀이해 찍는데, 도구가 그것을 따로 셌기 때문이다. 지금은 클래스 기록 하나에서 한 번만 읽는다.

F5와 F6은 검사할 때 값이 남아 있지 않아 집계에서 뺐다. 프로파일은 `balanced`였다. F5에서는 `osd.0`에 `osd_max_backfills`를 3으로 설정했다. F6에서는 `osd_mclock_scheduler_client_res`를 먼저 `osd.0`에, 이어서 `osd`에 설정해 봤다.

아홉 번 모두 `ceph config set`은 성공했다. 그런데 5초 뒤에 `ceph config dump`로 보니 그 항목이 없었다. Ceph가 아무 메시지도 없이 값을 지웠다. 운영자는 `ceph config set`의 결과만 봐서는 값이 사라진 줄 알 수 없었다.

`osd`에 `osd_max_backfills`를 3으로 설정해 보니 원래 있던 1까지 사라졌다. 1은 다시 넣어 뒀다.

## 새로 만든 클러스터에서는 어떻게 나오는가
앞에서 Rook으로 만든 시험 클러스터를 처음 검사했을 때 참고가 12건 나왔다. Rook으로 클러스터를 만들기만 해도 12건이 나올까?

QEMU로 가상 머신 한 대(aarch64, CPU 6개, 메모리 14 GiB)를 띄우고 8 GiB짜리 raw 디스크 세 개를 붙였다. 매번 이 한 대에 OSD 세 개짜리 클러스터를 새로 만들고 시험이 끝나면 지웠다. Rook은 v1.20.6을 썼다.

0단계에서는 클러스터를 만들자마자 `ceph-drift`를 돌렸다. 1단계에서는 mClock 프로파일을 `high_recovery_ops`로 설정했다가 지웠다. 2단계에서는 `osd_max_backfills`를 설정했다가 지웠다.

3단계에서는 `ceph tell`로 실행 중인 `osd.0`의 `osd_recovery_max_active`를 5로 바꿨다. 여섯 경우 모두 이때부터 6단계까지 `runtime-only` 경고와 `mclock-ignores` 참고가 한 건씩 나왔다.

4단계에서는 F8처럼 프로파일을 `custom`으로, 복구 상한을 0.1로 뒀다가 프로파일을 먼저 지우고 상한을 지웠다. 이어서 풀의 복제본 수를 2에서 3으로 늘리고 20초 뒤(5단계)와 40초 뒤(6단계)에 다시 검사했다.

아래는 [시험 스크립트](https://github.com/DPS0340/ceph-benchmark/tree/main/scripts/lab)를 돌린 [결과](https://github.com/DPS0340/ceph-benchmark/blob/main/results/lab.txt)이다. 5단계에는 `stale-scheduler-limit` 오류가 난 OSD 수만 적었다.

| 실험 | 배포 도구 | Ceph | 0 ~ 2단계 | 5단계 |
|---|---|---|---|---|
| L2 | cephadm | 19.2.7 | 없음 | 1개 |
| L3 | cephadm | 20.2.5 | 없음 | 2개 |
| L4 | cephadm | 21.2.0 | 없음 | 없음 |
| L5 | Rook | 19.2.7 | 없음 | 1개 |
| L6 | Rook | 20.2.5 | 없음 | 1개 |
| L7 | Rook | 20.2.5 | 참고 12건 | 1개 |

L6에서는 2단계까지 아무것도 나오지 않았다. L7에서는 `rook-config-override`의 `[global]`에 앞의 시험 클러스터와 같은 네 항목을 넣었다. 그러자 0단계부터 `outside-mon`이 OSD 세 개에서 네 건씩, 모두 12건 나왔다. L6보다 경고가 더 나오지는 않았다.

OSD 세 개가 같은 네 항목을 파일에서 읽었다. 앞의 시험 클러스터에서도 `outside-mon`이 항목마다 세 건씩 나온 까닭이다.

백필을 시작하고 20초 뒤에는 Ceph 19.2.7과 20.2.5의 다섯 경우 모두 `stale-scheduler-limit` 오류가 났다. 40초 뒤에는 백필이 끝나 이 오류가 한 건도 나오지 않았다.

L4에서도 `ceph-drift`는 Ceph 21의 큐를 읽었다. Ceph 21은 클래스 번호 뒤에 `(background_recovery)`처럼 이름을 덧붙이지만, 나머지 형식은 같다. 20초 뒤 큐에는 기다리는 복구 요청이 없었다. 그래서 오류도 나오지 않았다. 이것만으로는 상한이 사라졌다고 말할 수 없다. 다만 OSD 세 개 모두 복구 클래스의 `prev_tag`가 0이었다. OSD가 뜬 뒤로 상한 태그를 받은 복구 요청이 하나도 없었다는 뜻이다. 실험 V에서 Ceph 21.2.0이 지운 상한을 남기지 않은 것과 맞는다.

Ceph 21에서 요청이 실제로 쌓인 큐도 읽어 봤다. 21.2.0 클러스터를 하나 더 만들고, 이번에는 복구 상한 0.1을 지우지 않고 둔 채 백필을 돌렸다. 10초에서 60초 사이에 큐를 다섯 번 읽었는데, 매번 복구 요청 하나가 상한 태그를 달고 기다리고 있었다. `ceph-drift`는 이 요청을 읽었고, 상한이 설정에 그대로 있으니 오류를 내지 않았다. 상한과 프로파일을 지우자 큐가 비었고 백필은 25초 안에 끝났다. Ceph 18은 이 arm64 가상 머신에서 `ceph-osd --mkfs`를 실행하다가 세그멘테이션 오류가 나서 시험하지 못했다.

## 검사의 한계
* mon에서 적용 대상을 호스트나 장치 클래스로 좁히는 조건을 마스크라고 한다. `ceph-drift`는 `host:`, `class:` 같은 마스크가 붙은 항목을 건너뛴다.
* 큐 검사는 Ceph 18 ~ 21의 `dump_op_pq_state` 출력을 읽는다. 내장 프로파일의 상한은 Ceph 21에서도 같다. 큐에 복구 요청이 없으면 남은 상한을 찾지 못한다.
* `dump_op_pq_state` 명령이 실패하면 해당 OSD의 큐 검사를 건너뛴다. 나머지 검사는 계속한다.
* 기다리는 요청이 없으면 상한 태그를 볼 수 없다. 부하를 걸지 않은 첫 실행에서 오류가 0건이었다고 해서 남은 상한이 없다고 단정할 수는 없다.
* OSD에 남은 복구 상한은 큐를 읽는 순간 그 OSD에서 복구 요청이 기다리고 있을 때만 보인다.
* 오탐을 센 시험은 한 클러스터에서 했다. 내가 직접 값을 어긋나게 해서 어느 항목이 어긋났는지 미리 알았다.
* 이 시험에서는 검사마다 한 항목만 골랐다. 각 경우를 세 번씩만 되풀이했다.
* 클러스터를 새로 만든 시험은 호스트 한 대에 작은 디스크 세 개를 붙여 각 경우를 한 번씩만 돌렸다.

## Conclusion
* `ceph config get`으로 확인한 값이 기대한 대로여도 `ceph config show osd.N`에서 값과 출처를 함께 본다. 이번에 OSD는 100 대신 설정 파일의 1을 읽었다. 복구 대기 시간은 mClock이 0.1에서 0으로 바꿨다.
* `ceph-drift`가 찾은 차이가 읽기 속도와 백필 시간에 얼마나 영향을 주는지는 따로 재야 한다. 이 클러스터에서는 `osd_recovery_max_single_start`를 1에서 100으로 올려도 백필이 빨라지지 않았다.
* Ceph 18 ~ 20에서 상한을 지웠는데도 백필이 여전히 느리면 백필 도중에 `ceph-drift`를 돌린다. 대기 중인 복구 요청의 상한 태그와 복구 속도를 함께 본다.
* 일부러 어긋나게 한 값이 검사할 때까지 남은 경우는 15번이었다. `ceph-drift`는 15번 모두 찾아냈다. 값이 어긋나지 않은 12번에는 오탐이 없었다.
* Ceph 19.2.7과 20.2.5로 새로 만든 클러스터 다섯 개 모두에서 백필을 시작하고 20초 뒤에 설정에서 지운 복구 상한을 찾아냈다.

## References
* [ceph-drift 소스 코드와 사용법](https://github.com/DPS0340/ceph-benchmark/tree/main/tools/ceph-drift)
* [ceph-drift v0.1.0 릴리스](https://github.com/DPS0340/ceph-benchmark/releases/tag/ceph-drift-v0.1.0)
* [Ceph 백필 중에 클라이언트의 처리량은 얼마나 줄어드는가](/blog/Ceph-Backfill-And-Client-Starvation)
* [Ceph 트래커 84391](https://tracker.ceph.com/issues/84391)
* [Ceph 풀 리퀘스트 75242](https://github.com/ceph/ceph/pull/75242)
* [Ceph 풀 리퀘스트 75320](https://github.com/ceph/ceph/pull/75320)
