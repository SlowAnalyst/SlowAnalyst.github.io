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
6. 설정에서 지운 상한을 어떻게 찾는가
7. 검사의 한계
8. Conclusion
0. References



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

이 동작은 [Ceph 트래커 84391](https://tracker.ceph.com/issues/84391)로 보고했다. Ceph 20.2 계열을 고치는 [풀 리퀘스트 75242](https://github.com/ceph/ceph/pull/75242)도 올렸다.

## 검사의 한계
* mon에서 적용 대상을 호스트나 장치 클래스로 좁히는 조건을 마스크라고 한다. `ceph-drift`는 `host:`, `class:` 같은 마스크가 붙은 항목을 건너뛴다.
* 큐 검사는 Ceph 18 ~ 20의 `dump_op_pq_state` 출력만 읽는다. Ceph 21에서는 출력 형식이 바뀌었다. 내장 프로파일의 상한도 Ceph 18 ~ 20의 값을 쓴다.
* `dump_op_pq_state` 명령이 실패하면 해당 OSD의 큐 검사를 건너뛴다. 나머지 검사는 계속한다.
* 기다리는 요청이 없으면 상한 태그를 볼 수 없다. 부하를 걸지 않은 첫 실행에서 오류가 0건이었다고 해서 남은 상한이 없다고 단정할 수는 없다.
* 도구를 돌려 본 클러스터는 하나이다.

## Conclusion
* `ceph config get`으로 확인한 값이 기대한 대로여도 `ceph config show osd.N`에서 값과 출처를 함께 본다. 이번에 OSD는 100 대신 설정 파일의 1을 읽었다. 복구 대기 시간은 mClock이 0.1에서 0으로 바꿨다.
* Ceph 18 ~ 20에서 상한을 지웠는데도 백필이 여전히 느리면 백필 도중에 `ceph-drift`를 돌린다. 대기 중인 복구 요청의 상한 태그와 복구 속도를 함께 본다.

## References
* [ceph-drift 소스 코드와 사용법](https://github.com/DPS0340/ceph-benchmark/tree/main/tools/ceph-drift)
* [Ceph 백필 중에 클라이언트의 처리량은 얼마나 줄어드는가](/blog/Ceph-Backfill-And-Client-Starvation)
* [Ceph 트래커 84391](https://tracker.ceph.com/issues/84391)
* [Ceph 풀 리퀘스트 75242](https://github.com/ceph/ceph/pull/75242)
