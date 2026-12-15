# 보너스 과제 — 방화벽 규칙과 접근 제어 목록 되돌렸다 다시 적용하기

> 배움 포인트(미션 5절 인용): *"복구 비용이 가장 큰 사고는 접속을 잃는 것이므로, 되돌리기를
> 미리 수행해 두면 그 사고를 연습 안에서 다룰 수 있다."*

되돌린 대상은 둘이다.

1. 요구사항 2에서 넣은 방화벽 허용 규칙 두 개 (`20022/tcp`, `15034/tcp`)
2. 요구사항 4에서 `agent-test`에 설정한 접근 제어 목록 항목

미션 지침대로 **SSH 포트는 되돌리지 않았다.** 접속을 잃으면 컨테이너는 `docker exec`으로만
들어갈 수 있어, 연습으로 얻는 것보다 잃는 것이 크다.

절차는 [수행 내역서 2절](worklog.md#2-되돌리기-절차-설정-변경-전에-기록)에 설정을 바꾸기 전에
적어 둔 것을 그대로 썼다.

## 1. 되돌리는 명령과 다시 적용하는 명령

| 설정 | 넣을 때 쓴 명령 | 되돌리는 명령 | 다시 적용하는 명령 | 확인 명령 |
|---|---|---|---|---|
| 방화벽 — SSH 포트 허용 | `sudo ufw allow 20022/tcp` | `sudo ufw delete allow 20022/tcp` | `sudo ufw allow 20022/tcp` | `sudo ufw status numbered` |
| 방화벽 — 앱 포트 허용 | `sudo ufw allow 15034/tcp` | `sudo ufw delete allow 15034/tcp` | `sudo ufw allow 15034/tcp` | `sudo ufw status numbered` |
| 접근 제어 목록 — 현재 항목 | `sudo setfacl -m u:agent-test:r-x $AH/upload_files` | `sudo setfacl -x u:agent-test $AH/upload_files` | `sudo setfacl -m u:agent-test:r-x $AH/upload_files` | `sudo getfacl $AH/upload_files` |
| 접근 제어 목록 — 기본 항목 | `sudo setfacl -m d:u:agent-test:r-x $AH/upload_files` | `sudo setfacl -x d:u:agent-test $AH/upload_files` | `sudo setfacl -m d:u:agent-test:r-x $AH/upload_files` | `sudo getfacl $AH/upload_files` |

(`AH`는 기준 디렉토리 `/home/agent-admin/agent-app`을 넣어 둔 셸 변수다.)

두 도구의 되돌리기 방식이 다르다.

- **UFW**는 넣은 명령 앞에 `delete`를 붙이면 된다. `allow`로 넣었으면 `delete allow`로 뺀다.
  규칙 번호(`sudo ufw delete 1`)로도 지울 수 있지만 번호는 지울 때마다 밀려서, 두 줄을
  연달아 지우면 두 번째에 엉뚱한 규칙이 지워질 수 있다. 그래서 번호 대신 규칙을 그대로 적었다.
- **setfacl**은 넣을 때 `-m`(modify), 뺄 때 `-x`(remove)로 옵션이 바뀐다. 뺄 때는 권한을 적지
  않고 대상만 적는다(`u:agent-test:r-x`가 아니라 `u:agent-test`). 기본 항목은 `d:`를 붙여
  따로 빼야 한다 — 현재 항목만 빼면 앞으로 만들어지는 파일에는 규칙이 계속 붙는다.

## 2. 되돌린 시점의 확인 출력

### 2.1 되돌리기 직전 상태

```
ych@devbox:~$ sudo ufw status numbered
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 20022/tcp                  ALLOW IN    Anywhere
[ 2] 15034/tcp                  ALLOW IN    Anywhere
[ 3] 20022/tcp (v6)             ALLOW IN    Anywhere (v6)
[ 4] 15034/tcp (v6)             ALLOW IN    Anywhere (v6)

ych@devbox:~$ sudo getfacl --omit-header $AH/upload_files
getfacl: Removing leading '/' from absolute path names
user::rwx
user:agent-test:r-x
group::rwx
mask::rwx
other::---
default:user::rwx
default:user:agent-test:r-x
default:group::rwx
default:mask::rwx
default:other::---
```

### 2.2 되돌리기 실행과 결과

```
ych@devbox:~$ sudo ufw delete allow 20022/tcp
Rule deleted
Rule deleted (v6)
ych@devbox:~$ sudo ufw delete allow 15034/tcp
Rule deleted
Rule deleted (v6)
ych@devbox:~$ sudo setfacl -x u:agent-test $AH/upload_files
ych@devbox:~$ sudo setfacl -x d:u:agent-test $AH/upload_files
ych@devbox:~$ sudo ufw status numbered
Status: active
ych@devbox:~$ sudo getfacl --omit-header $AH/upload_files
getfacl: Removing leading '/' from absolute path names
user::rwx
group::rwx
mask::rwx
other::---
default:user::rwx
default:group::rwx
default:mask::rwx
default:other::---
ych@devbox:~$ sudo ls -ld $AH/upload_files
drwxrws---+ 2 agent-admin agent-common 4096 Dec 15 21:55 /home/agent-admin/agent-app/upload_files
```

방화벽은 `Status: active` 한 줄만 남고 규칙 목록이 통째로 사라졌다. 방화벽 자체는 켜진 채이고
기본 정책이 `deny (incoming)`이므로, 이 상태는 **들어오는 접속이 하나도 허용되지 않는 상태**다.

접근 제어 목록에서는 `user:agent-test:r-x`와 `default:user:agent-test:r-x` 두 줄이 사라졌다.
그런데 `ls -ld`의 권한 끝에는 `+`가 그대로 남아 있다. `default:` 항목들이 아직 있기 때문이다.
`+`는 "접근 제어 목록이 걸려 있다"는 표시일 뿐이라, 내가 넣은 항목이 빠졌는지는 `+`가 아니라
`getfacl`로 봐야 한다는 것을 여기서 확인했다.

### 2.3 되돌아갔는지 동작으로 확인

출력이 바뀐 것만으로는 부족해서, 실제로 접근해 봤다.

**접근 제어 목록** — 재적용 전에는 `agent-test`가 파일을 만들 수 있다.

```
ych@devbox:~$ sudo -u agent-test touch $AH/upload_files/test-note.txt
ych@devbox:~$ sudo ls -l $AH/upload_files
total 0
-rw-rw----+ 1 agent-dev  agent-common 0 Dec 15 21:55 dev-note.txt
-rw-rw----+ 1 agent-test agent-common 0 Dec 15 22:00 test-note.txt
```

요구사항 4에서는 같은 명령이 `Permission denied`였다. 접근 제어 목록을 빼자 `agent-test`가
`agent-common` 그룹의 `rwx`를 그대로 받게 되어 쓰기가 통과한다. **그룹 권한만으로는
`agent-test`를 읽기 전용으로 둘 수 없다**는 것이 이 한 줄로 드러난다.

**방화벽** — 같은 도커 네트워크에 임시 컨테이너를 띄워 밖에서 두드려 봤다.

```
$ docker run --rm ubuntu:22.04 bash -c '...포트별 접속 시도...'
port 20022  응답 없음 - 5초 타임아웃 (5초)
port 15034  응답 없음 - 5초 타임아웃 (5초)
```

20022번은 sshd가 그대로 듣고 있는데도 타임아웃이다. 서비스가 아니라 **방화벽이 막고 있다**는
뜻이다. 서버 안에서 `ss -tlnH`로 보면 여전히 `LISTEN` 상태라, 안에서 보는 것과 밖에서
닿는 것은 별개라는 점이 분명해진다.

## 3. 다시 적용한 시점의 확인 출력

```
ych@devbox:~$ sudo rm -f $AH/upload_files/test-note.txt
ych@devbox:~$ sudo ufw allow 20022/tcp
Rule added
Rule added (v6)
ych@devbox:~$ sudo ufw allow 15034/tcp
Rule added
Rule added (v6)
ych@devbox:~$ sudo setfacl -m u:agent-test:r-x $AH/upload_files
ych@devbox:~$ sudo setfacl -m d:u:agent-test:r-x $AH/upload_files
ych@devbox:~$ sudo ufw status numbered
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 20022/tcp                  ALLOW IN    Anywhere
[ 2] 15034/tcp                  ALLOW IN    Anywhere
[ 3] 20022/tcp (v6)             ALLOW IN    Anywhere (v6)
[ 4] 15034/tcp (v6)             ALLOW IN    Anywhere (v6)

ych@devbox:~$ sudo getfacl --omit-header $AH/upload_files
getfacl: Removing leading '/' from absolute path names
user::rwx
user:agent-test:r-x
group::rwx
mask::rwx
other::---
default:user::rwx
default:user:agent-test:r-x
default:group::rwx
default:mask::rwx
default:other::---
ych@devbox:~$ sudo -u agent-test touch $AH/upload_files/test-note.txt
touch: cannot touch '/home/agent-admin/agent-app/upload_files/test-note.txt': Permission denied
ych@devbox:~$ sudo -u agent-test ls -l $AH/upload_files
total 0
-rw-rw----+ 1 agent-dev agent-common 0 Dec 15 21:55 dev-note.txt
```

```
$ docker run --rm ubuntu:22.04 bash -c '...포트별 접속 시도...'
port 20022  연결 성공                  (0초)
port 15034  Connection refused             (0초)
```

되돌리기 전 상태와 비교하면 이렇다.

| 확인 항목 | 되돌리기 전 | 되돌린 뒤 | 다시 적용한 뒤 |
|---|---|---|---|
| `ufw status numbered` 규칙 수 | 4줄 | 0줄 | 4줄 (번호와 순서까지 동일) |
| 밖에서 20022 접속 | 연결 성공 | 타임아웃 | 연결 성공 |
| 밖에서 15034 접속 | Connection refused | 타임아웃 | Connection refused |
| `getfacl`의 `agent-test` 항목 | 현재·기본 2줄 | 없음 | 현재·기본 2줄 |
| `agent-test`의 쓰기 | Permission denied | 파일 생성됨 | Permission denied |
| `agent-test`의 읽기 | 가능 | 가능 | 가능 |

여섯 줄이 모두 원래 값으로 돌아왔다. 되돌리는 동안 `agent-test`가 만든 `test-note.txt`는
다시 적용하기 전에 지웠다. 되돌리기 연습 때문에 생긴 파일을 남겨 두면 다음에 디렉토리
상태를 확인할 때 "이 파일은 왜 여기 있지?"가 되기 때문이다.

## 4. 해 보고 알게 된 것

- **방화벽을 켠 채로 규칙만 빼면 "전부 차단" 상태가 된다.** `ufw disable`로 끄는 것과 정반대다.
  끄면 다 열리고, 켠 채 규칙을 비우면 다 막힌다. 되돌리기 절차를 적을 때 이 둘을 구분하지 않으면
  "방화벽을 원래대로"라는 말이 정반대 결과를 낳을 수 있다.
- **`ufw delete`를 규칙 번호로 하면 위험하다.** 번호는 하나 지울 때마다 다시 매겨진다.
  두 줄을 지우려고 `delete 1`을 두 번 하면 두 번째에는 원래 2번이 아니라 밀려 올라온 규칙이
  지워진다. 규칙을 그대로 적는 방식이 안전하다.
- **접근 제어 목록의 `+` 표시는 되돌림 여부를 알려 주지 않는다.** 기본 항목이 남아 있으면
  `+`도 남는다. 확인은 `getfacl`로 해야 한다.
- **되돌아갔는지는 출력보다 동작으로 보는 쪽이 확실하다.** `getfacl`에서 줄이 사라진 것보다
  `agent-test`가 실제로 파일을 만들어 버린 쪽이 증거로 강하다. 설정이 사라졌다는 사실과
  그래서 무엇이 가능해졌는지는 다른 이야기다.
- **밖에서 확인할 길을 미리 만들어 둬야 한다.** 서버 안에서 자기 주소로 접속하면 루프백으로
  빠져서 방화벽을 타지 않는다. 임시 컨테이너 한 대가 그 역할을 했다.
