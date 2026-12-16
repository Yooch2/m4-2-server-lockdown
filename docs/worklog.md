# 요구사항 수행 내역서 — 내 서버에 아무나 못 들어오게 문단속하기

리눅스 서버 한 대에서 들어오는 접속 경로를 두 개로 줄이고, 관리자·개발자·테스터 세 역할에
맞는 계정과 그룹을 만들어 공용 자료와 보안 자료의 접근 범위를 나눈 기록이다.
문서에 붙인 출력은 전부 내 실습 환경에서 직접 실행해 복사한 표준 출력 원문이다.

## 실습 환경

| 항목 | 값 |
|---|---|
| OS | Ubuntu 22.04.5 LTS |
| 실행 형태 | 도커 컨테이너 1대 (호스트명 `devbox`) |
| 아키텍처 | `aarch64` (arm64) — 제공 실행 파일은 `agent-app-linux-arm64`를 선택 |
| 포트 매핑 | 호스트 20022 → 컨테이너 20022, 호스트 15034 → 컨테이너 15034 |
| 추가 권한 | `--cap-add NET_ADMIN` (방화벽 규칙 적용에 필요) |
| 작업 계정 | `ych` (uid 1000, `sudo` 그룹 소속, 역할별 그룹에는 넣지 않음) |
| 방화벽 도구 | UFW 0.36.1 |
| 비상 접근 수단 | 호스트에서 `docker exec -u ych codyssey-linux bash` |

이 컨테이너는 앞선 미션("아무나 내 문서를 삭제하지 못하게 하기")에서 쓰던 것을 계정과
디렉토리를 유지한 채 이어 썼다. 다만 그때는 포트 매핑이 `20022 → 22`여서, 이번에 SSH 포트를
컨테이너 안에서 20022로 바꾸면 호스트에서 들어오는 길과 어긋난다. 포트 매핑은 컨테이너를
만들 때만 지정할 수 있으므로 파일시스템을 그대로 옮겨 매핑만 바꿔 다시 띄웠다.

```
$ docker export codyssey-linux -o cl.tar
$ docker import cl.tar codyssey-linux:m4-2base
$ docker rm -f codyssey-linux
$ docker run -d --name codyssey-linux --init --hostname devbox \
    -p 20022:20022 -p 15034:15034 --cap-add NET_ADMIN \
    codyssey-linux:m4-2base tail -f /dev/null
$ docker port codyssey-linux
15034/tcp -> 0.0.0.0:15034
15034/tcp -> [::]:15034
20022/tcp -> 0.0.0.0:20022
20022/tcp -> [::]:20022
```

계정 암호는 실습용으로 따로 정했고 이 저장소 어디에도 적지 않는다.

## 목차

1. [작업 순서](#1-작업-순서)
2. [되돌리기 절차 (설정 변경 전에 기록)](#2-되돌리기-절차-설정-변경-전에-기록)
3. [요구사항 1 — SSH 접속 보안](#3-요구사항-1--ssh-접속-보안)
4. [요구사항 2 — 방화벽 정책 구성](#4-요구사항-2--방화벽-정책-구성)
5. [요구사항 3 — 역할 계정과 그룹 구성](#5-요구사항-3--역할-계정과-그룹-구성)
6. [요구사항 4 — 디렉토리 권한 분리](#6-요구사항-4--디렉토리-권한-분리)
7. [요구사항 5 — 환경 변수와 키 파일 구성](#7-요구사항-5--환경-변수와-키-파일-구성)
8. [요구사항 6 — 애플리케이션 실행 점검](#8-요구사항-6--애플리케이션-실행-점검)
9. [선택과 판단의 이유](#9-선택과-판단의-이유)
10. [점검 체크리스트](#10-점검-체크리스트)

---

## 1. 작업 순서

실제로 수행한 차례대로 적는다. 순서를 이렇게 잡은 이유는 각 항목에 적었다.

| 순서 | 한 일 | 이 순서인 이유 |
|---|---|---|
| 1 | 되돌리기 절차를 먼저 문서에 기록 | 접속이 끊기는 사고는 되돌릴 방법을 적어 두기 전에는 손댈 수 없다 |
| 2 | 방화벽 허용 규칙 2개를 먼저 추가 (`ufw`는 아직 비활성) | 기본 차단 정책이 켜지는 순간 쓰고 있던 접속까지 끊긴다 |
| 3 | `sshd_config` 백업 → 포트 20022, root 원격 로그인 차단 | 방화벽에 20022가 이미 열려 있어야 포트를 바꿔도 길이 남는다 |
| 4 | `sshd -t` 문법 검사 후 sshd 시작, 새 접속으로 점검 | 쓰던 접속을 닫지 않은 채 새 접속으로 확인해야 사고를 되돌릴 수 있다 |
| 5 | 방화벽 활성화 후 허용 포트가 둘뿐인지 확인 | 규칙이 먼저 들어가 있으므로 켜도 접속이 유지된다 |
| 6 | 역할 계정 3개와 그룹 2개 생성, `sudoers` 규칙 작성 | 디렉토리 권한을 그룹으로 나누려면 그룹이 먼저 있어야 한다 |
| 7 | 기준 디렉토리와 하위 디렉토리 권한 분리, 접근 제어 목록 설정 | 환경 변수가 가리킬 경로가 먼저 존재해야 한다 |
| 8 | 환경 변수 4종과 키 파일 구성 | 애플리케이션이 읽을 값이므로 실행 직전에 고정한다 |
| 9 | 애플리케이션을 일반 계정으로 실행해 점검 5단계 통과 | 앞의 설정이 모두 맞아야 다섯 단계가 끝까지 통과한다 |

---

## 2. 되돌리기 절차 (설정 변경 전에 기록)

설정을 건드리기 전에 적어 둔 내용을 그대로 싣는다. 되돌리기에서 가장 비싼 사고는 **접속을
잃는 것**이라, SSH와 방화벽은 "되돌릴 방법"과 "되돌릴 수 없을 때 들어갈 길"을 따로 적었다.

### 2.1 비상 접근 수단

방화벽이나 SSH 설정을 잘못 건드려 22번도 20022번도 열리지 않게 되면, 네트워크를 거치지 않는
길이 하나 남아 있어야 한다. 이 환경은 컨테이너이므로 호스트에서 바로 들어갈 수 있다.

```
$ docker exec -u ych -it codyssey-linux bash
```

이 경로는 sshd와 방화벽을 거치지 않는다. 가상 머신이라면 하이퍼바이저 콘솔이 같은 역할을 한다.

### 2.2 되돌리기 표

| 대상 | 변경 전 상태를 남기는 방법 | 되돌리는 명령 | 되돌아갔는지 확인 |
|---|---|---|---|
| SSH 설정 파일 | `sudo cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.<날짜>` | `sudo cp -p /etc/ssh/sshd_config.bak.<날짜> /etc/ssh/sshd_config` → `sudo sshd -t` → sshd 재시작 | `sudo sshd -T \| grep -E "^port\|^permitrootlogin"` |
| sshd 프로세스 | 바꾸기 전 PID를 `pgrep sshd`로 적어 둔다 | `sudo pkill sshd; sudo mkdir -p /run/sshd; sudo /usr/sbin/sshd` | `ss -tlnH \| grep 20022` |
| 방화벽 허용 규칙 | 규칙 추가 전 `sudo ufw status numbered` 출력을 남긴다 | `sudo ufw delete allow 20022/tcp` / `sudo ufw delete allow 15034/tcp` | `sudo ufw status verbose` |
| 방화벽 활성 상태 | 켜기 전 상태가 `Status: inactive`임을 남긴다 | `sudo ufw disable` (규칙까지 비우려면 `sudo ufw reset`) | `sudo ufw status` |
| 접근 제어 목록 | 설정 전 `getfacl <경로>` 출력을 남긴다 | `sudo setfacl -x u:agent-test <경로>` / 기본 항목은 `sudo setfacl -x d:u:agent-test <경로>` (전부 비우려면 `-k` 와 `-b`) | `getfacl <경로>` |
| 역할 그룹 소속 | 넣기 전 `id <계정>` 출력을 남긴다 | `sudo gpasswd -d <계정> <그룹>` | `id <계정>` |
| 역할 계정·그룹 | 생성 전에는 존재하지 않았다 | `sudo userdel -r agent-admin` 등 → `sudo groupdel agent-core` | `getent passwd \| grep agent-` |
| 디렉토리 권한 | 만들기 전에는 존재하지 않았다 | `sudo rm -rf <기준 디렉토리>` / `sudo rm -rf /var/log/agent-app` | `ls -ld <경로>` |
| 환경 변수 | 설정 파일을 새로 만들었으므로 지우면 원래대로다 | `rm ~/.agent_env` 와 프로파일에 추가한 줄 삭제 | 새 셸에서 `env \| grep AGENT_` |
| `sudoers` 규칙 | `/etc/sudoers.d/` 에 새 파일로 분리해 넣는다 | `sudo rm /etc/sudoers.d/agent-admin` | `sudo visudo -cf /etc/sudoers` |

### 2.3 SSH 포트를 바꿀 때 지키는 순서

1. 방화벽 허용 목록에 20022를 **먼저** 넣는다.
2. `sshd_config`를 백업한다.
3. 값을 고친 뒤 `sudo sshd -t`로 문법을 검사한다. 여기서 걸리면 재시작하지 않는다.
4. 쓰고 있던 접속은 그대로 둔 채 sshd를 다시 띄운다.
5. **새 터미널**에서 20022로 접속해 로그인이 되는 것을 확인한다.
6. 새 접속이 성공한 뒤에야 원래 접속을 닫는다.

5번이 실패하면 아직 살아 있는 원래 접속에서 2번 백업으로 되돌린다. 원래 접속까지 잃었으면
2.1의 `docker exec`로 들어간다.

`sudoers`를 고칠 때도 같은 이유로 `/etc/sudoers`를 직접 편집하지 않고 `/etc/sudoers.d/` 아래
파일로 분리한 뒤 `visudo -cf`로 검사한다. 문법이 깨진 `sudoers`는 `sudo` 자체를 못 쓰게 만들어
복구가 어렵다.

---

## 3. 요구사항 1 — SSH 접속 보안

접속 포트를 20022로 바꾸고 root 원격 로그인을 막았다. 아래 출력은 전부 실제 세션 로그이며,
`ssh` 접속 직후 나오는 배너 11줄만 `[접속 배너 생략]`으로 줄였다.

### 3.1 변경 전 백업과 sshd 기동

포트를 바꾸기 전에 설정 파일을 먼저 복사해 두었다. 되돌릴 파일이 없으면 문법이 깨졌을 때
손으로 다시 쓰는 수밖에 없다.

```
ych@devbox:~$ sudo cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.20261216
ych@devbox:~$ ls -l /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.20261216
-rw-r--r-- 1 root root 3254 Oct  8 17:31 /etc/ssh/sshd_config
-rw-r--r-- 1 root root 3254 Oct  8 17:31 /etc/ssh/sshd_config.bak.20261216
ych@devbox:~$ sudo sshd -T | grep -E "^port|^permitrootlogin"
Missing privilege separation directory: /run/sshd
ych@devbox:~$ sudo mkdir -p /run/sshd
ych@devbox:~$ sudo /usr/sbin/sshd
ych@devbox:~$ pgrep -a sshd
3971 sshd: /usr/sbin/sshd [listener] 0 of 10-100 startups
ych@devbox:~$ ss -tlnH
LISTEN          0                128                        0.0.0.0:22                     0.0.0.0:*
LISTEN          0                128                           [::]:22                        [::]:*
```

`sshd -T`가 `Missing privilege separation directory: /run/sshd`로 먼저 걸렸다. 컨테이너는
`/run` 아래가 비어 있는 상태로 시작하기 때문에 이 디렉토리를 직접 만들어야 sshd가 뜬다.
순서를 바꿔 `mkdir` 먼저 하고 나서 sshd를 띄웠다.

### 3.2 접속을 유지한 채 포트 바꾸기

여기가 이 요구사항의 핵심이다. 22번으로 접속 하나를 열어 두고(`/dev/pts/1`), **그 접속 안에서**
포트를 바꾼 뒤, 그 접속이 살아 있는 상태에서 20022로 새 접속(`/dev/pts/2`)을 만들었다.

```
ych@devbox:~$ ssh ych@localhost
ych@localhost's password:
[접속 배너 생략]
Last login: Tue Dec 15 21:45:13 2026 from ::1
ych@devbox:~$ tty
/dev/pts/1
ych@devbox:~$ sudo -v
[sudo] password for ych:
ych@devbox:~$ sudo sed -i 's/^#Port 22$/Port 20022/' /etc/ssh/sshd_config
ych@devbox:~$ sudo sed -i 's/^#PermitRootLogin prohibit-password$/PermitRootLogin no/' /etc/ssh/sshd_config
ych@devbox:~$ grep -nE "^(Port|PermitRootLogin)" /etc/ssh/sshd_config
14:Port 20022
33:PermitRootLogin no
ych@devbox:~$ sudo sshd -t && echo "문법 검사 통과"
문법 검사 통과
ych@devbox:~$ cat /run/sshd.pid
3971
ych@devbox:~$ sudo kill $(cat /run/sshd.pid)
ych@devbox:~$ sudo /usr/sbin/sshd
ych@devbox:~$ ss -tlnH
LISTEN          0               128                      0.0.0.0:20022                     0.0.0.0:*
LISTEN          0               128                         [::]:20022                        [::]:*
ych@devbox:~$ echo "22번으로 열어 둔 이 접속은 아직 살아 있다"
22번으로 열어 둔 이 접속은 아직 살아 있다
ych@devbox:~$ ssh -p 20022 ych@localhost
ych@localhost's password:
[접속 배너 생략]
Last login: Tue Dec 15 21:45:56 2026 from ::1
ych@devbox:~$ tty
/dev/pts/2
ych@devbox:~$ echo "새 포트 20022 로 접속 성공"
새 포트 20022 로 접속 성공
ych@devbox:~$ exit
logout
Connection to localhost closed.
ych@devbox:~$ exit
logout
Connection to localhost closed.
```

`pkill sshd`가 아니라 `kill $(cat /run/sshd.pid)`를 쓴 이유가 여기 있다. `pkill sshd`는 이름이
맞는 프로세스를 전부 죽이기 때문에 접속 중인 세션까지 끊긴다. pid 파일에 적힌 것은 포트를
듣고 있는 **리스너 하나**뿐이라, 그것만 교체하면 이미 맺어진 연결은 그대로 남는다. 위 로그에서
`kill` 다음 줄의 명령이 계속 실행되는 것이 그 증거다(`/dev/pts/1` 세션이 끊기지 않았다).

새 접속이 성공한 뒤에야 두 접속을 차례로 닫았다. 만약 `/dev/pts/2` 접속이 실패했다면
아직 살아 있는 `/dev/pts/1`에서 백업 파일로 되돌릴 수 있었다.

### 3.3 설정 값과 리슨 상태 확인

설정 파일에 적힌 값(`sshd -T`)과 실제로 커널이 듣고 있는 포트(`ss`)는 다를 수 있다.
설정만 고치고 sshd를 다시 띄우지 않으면 파일에는 20022가 적혀 있어도 실제로는 22번이 열려 있다.
그래서 둘을 따로 확인했다.

```
ych@devbox:~$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 20022
permitrootlogin no
ych@devbox:~$ ss -tlnH | grep 20022
LISTEN 0      128    0.0.0.0:20022 0.0.0.0:*
LISTEN 0      128       [::]:20022    [::]:*
```

### 3.4 root 원격 로그인 차단 확인

```
ych@devbox:~$ ssh -p 20022 -o PreferredAuthentications=password -o NumberOfPasswordPrompts=1 root@localhost
root@localhost's password:
root@localhost: Permission denied (publickey,password).
ych@devbox:~$ echo "root 원격 로그인 시도 종료 코드: $?"
root 원격 로그인 시도 종료 코드: 255
```

암호 프롬프트는 뜨지만 어떤 암호를 넣어도 통과하지 못한다. `PermitRootLogin no`는 인증을
맞고 틀리고 이전에 root라는 계정 이름 자체를 거부하기 때문이다.

### 3.5 root를 막는 이유

`root`는 어느 리눅스 서버에나 **반드시 있고 이름이 똑같은** 계정이다. 공격하는 쪽에서 보면
계정 이름을 맞힐 필요가 없어 암호만 맞히면 된다. 그래서 무차별 대입 공격은 거의 항상
`root`를 먼저 노린다. root 로그인을 막아 두면 공격자는 "계정 이름 + 암호"를 둘 다 맞혀야 하고,
서버에 있는 일반 계정 이름은 밖에서 알기 어렵다.

포트를 22에서 옮기는 것도 같은 맥락이다. 22번은 전 세계 어디서나 SSH가 열려 있는 번호라
인터넷을 훑는 자동화 스캐너의 기본 표적이다. 포트를 옮긴다고 공격이 불가능해지는 것은 아니지만
(포트 스캔으로 찾을 수 있다) 아무 포트나 두드리는 대량 시도는 걸러진다. 둘 다 "공격을 막는"
장치라기보다 **공격 시도 자체를 줄여 로그에서 진짜 이상 신호를 보기 쉽게 만드는** 장치에 가깝다.

---

## 4. 요구사항 2 — 방화벽 정책 구성

### 4.1 방화벽 도구로 UFW를 고른 이유

UFW를 골랐다. 이유는 세 가지다.

**첫째, 실습 환경이 컨테이너라서 firewalld는 애초에 뜨지 않는다.** firewalld는 데몬으로 돌면서
D-Bus를 통해 명령을 받는 구조이고, 그 데몬은 systemd가 띄운다. 이 컨테이너는 PID 1이
systemd가 아니라 `tail -f /dev/null`이라 `systemctl`이 동작하지 않는다. 규칙을 넣을 수단
자체가 없는 도구를 고를 수는 없었다.

**둘째, 이번에 필요한 정책이 "포트 두 개만 열기"로 아주 단순하다.** UFW는 `ufw allow 20022/tcp`
한 줄이 규칙 하나에 그대로 대응한다. firewalld는 zone(public, internal 등)에 인터페이스를
묶고 그 zone에 서비스나 포트를 넣는 구조라, 인터페이스가 하나뿐이고 규칙이 둘뿐인 이 서버에서는
개념이 하나 더 얹히는 셈이다.

**셋째, 되돌리기가 대칭이다.** 넣은 명령이 `ufw allow 20022/tcp`이면 빼는 명령은
`ufw delete allow 20022/tcp`다. 되돌리기 절차를 미리 적어 둬야 하는 이번 과제에서는
"넣은 명령 앞에 delete를 붙이면 된다"는 단순함이 그대로 안전장치가 된다.

미션 지침대로 고르지 않은 firewalld는 설치하지 않았다. 따라서 firewalld가 이 환경에서
정말 안 서는지는 직접 확인한 것이 아니라 구조상 그렇다고 판단한 것이다.

### 4.2 규칙을 먼저 넣고 나서 켜기

순서가 중요하다. 기본 정책이 `deny (incoming)`인 방화벽을 **먼저 켜면** 그 순간 쓰고 있던
접속까지 끊긴다. 그래서 비활성 상태에서 허용 규칙 두 개를 먼저 넣었다.

```
ych@devbox:~$ sudo ufw status
Status: inactive
ych@devbox:~$ sudo ufw status numbered
Status: inactive
ych@devbox:~$ sudo ufw allow 20022/tcp
Rules updated
Rules updated (v6)
ych@devbox:~$ sudo ufw allow 15034/tcp
Rules updated
Rules updated (v6)
ych@devbox:~$ sudo ufw status numbered
Status: inactive
```

비활성 상태에서는 `status`가 규칙 목록을 보여주지 않고 `Status: inactive`만 찍는다.
규칙이 들어갔는지는 켠 다음에 확인했다.

### 4.3 활성화와 허용 포트 확인

```
ych@devbox:~$ sudo ufw enable
Firewall is active and enabled on system startup
ych@devbox:~$ y
bash: y: command not found
ych@devbox:~$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW IN    Anywhere
15034/tcp                  ALLOW IN    Anywhere
20022/tcp (v6)             ALLOW IN    Anywhere (v6)
15034/tcp (v6)             ALLOW IN    Anywhere (v6)
```

중간의 `y`는 내 실수다. `ufw enable`이 "기존 ssh 접속이 끊길 수 있다"는 확인 질문을 할 줄 알고
`y`를 미리 보냈는데, 입력이 터미널이 아닐 때는 묻지 않고 바로 켜져서 `y`가 명령으로 해석됐다.
설정에는 영향이 없다.

허용 항목은 네 줄이지만 **포트 기준으로는 20022/tcp와 15034/tcp 둘뿐**이다. `(v6)`가 붙은
두 줄은 같은 포트의 IPv6 규칙이라 UFW가 자동으로 함께 만든 것이다. 기본 정책은
`deny (incoming)`이므로 이 둘 말고 들어오는 접속은 전부 막힌다.

### 4.4 규칙이 커널에 실제로 들어갔는지

`ufw status`는 UFW가 자기 설정 파일을 읽어 보여주는 것이라, 규칙이 실제 커널에 적용됐는지는
한 겹 더 봐야 한다.

```
ych@devbox:~$ sudo iptables -S ufw-user-input
-N ufw-user-input
-A ufw-user-input -p tcp -m tcp --dport 20022 -j ACCEPT
-A ufw-user-input -p tcp -m tcp --dport 15034 -j ACCEPT
```

컨테이너를 만들 때 `--cap-add NET_ADMIN`을 준 것이 여기서 필요하다. 이 권한이 없으면
`ufw enable`이 `Status: active`라고는 찍어도 iptables 규칙을 넣지 못한다.

### 4.5 차단이 실제로 되는지 — 처음엔 잘못 검증했다

규칙이 보이는 것과 막히는 것은 다르다. 처음에는 서버 안에서 자기 주소로 접속해 봤다.

```
ych@devbox:~$ hostname -I
172.17.0.2
ych@devbox:~$ timeout 5 bash -c 'echo > /dev/tcp/172.17.0.2/9999' ; echo "비허용 포트 9999 결과: $?"
bash: connect: Connection refused
bash: line 1: /dev/tcp/172.17.0.2/9999: Connection refused
비허용 포트 9999 결과: 1
```

막힌 것처럼 보이지만 이건 방화벽이 한 일이 아니다. 자기 자신의 주소로 보낸 패킷은 커널이
`lo`(루프백)로 돌리는데, UFW는 `lo`로 들어온 패킷을 조건 없이 통과시킨다
(`ufw-before-input` 맨 앞에 `-i lo -j ACCEPT`가 있다). 즉 위의 `Connection refused`는
**9999번을 듣는 프로그램이 없어서** 커널이 되돌려 준 응답이지 차단이 아니다.

제대로 보려면 밖에서 들어오는 패킷이어야 한다. 같은 도커 네트워크에 임시 컨테이너를 하나
띄워 실습 서버의 주소로 두드려 봤다.

```
$ docker run --rm --name fwtest ubuntu:22.04 bash -c '
    for p in 20022 15034 9999 22; do
      s=$(date +%s)
      timeout 5 bash -c "echo > /dev/tcp/172.17.0.2/$p" 2>/dev/null; r=$?
      e=$(( $(date +%s) - s ))
      case $r in
        0)   m="연결 성공" ;;
        124) m="응답 없음 - 5초 타임아웃 (패킷이 버려짐)" ;;
        *)   m="Connection refused (커널이 RST 응답)" ;;
      esac
      printf "port %-6s %-37s (%d초)\n" $p "$m" $e
    done'
port 20022  연결 성공                         (0초)
port 15034  Connection refused (커널이 RST 응답) (0초)
port 9999   응답 없음 - 5초 타임아웃 (패킷이 버려짐) (5초)
port 22     응답 없음 - 5초 타임아웃 (패킷이 버려짐) (5초)
```

`172.17.0.2`는 실습 서버 컨테이너의 주소이고(`hostname -I`로 확인), 종료 코드로 셋을
구분한다. `0`이면 연결, `124`는 `timeout`이 끊은 것(응답 없음), 그 밖은 즉시 거절이다.

네 줄이 서로를 설명한다.

- **20022** — 허용돼 있고 sshd가 듣고 있으니 연결된다.
- **15034** — 허용돼 있지만 아직 애플리케이션을 띄우지 않았다. 방화벽은 통과했는데 받을
  프로그램이 없어서 커널이 즉시 거절 응답을 보낸다. 그래서 `Connection refused`이고 0초다.
- **9999, 22** — 허용 목록에 없어서 패킷이 조용히 버려진다. 거절 응답조차 오지 않으니
  5초를 꽉 기다리다 타임아웃된다.

**즉시 거절되는 것과 응답 없이 멈추는 것의 차이가 차단의 증거다.** 특히 22번이 타임아웃인 것은
원래 열려 있던 SSH 포트가 지금은 막혔다는 뜻이다. 포트를 옮기고 방화벽을 켠 결과가 여기서 보인다.

---

## 5. 요구사항 3 — 역할 계정과 그룹 구성

### 5.1 계정 3개와 그룹 2개

만들기 전에 먼저 없다는 것을 확인했다. 되돌릴 때 "원래 없었다"가 기준선이 된다.

```
ych@devbox:~$ id agent-admin
id: 'agent-admin': no such user
ych@devbox:~$ getent group agent-common agent-core
ych@devbox:~$ sudo groupadd agent-common
ych@devbox:~$ sudo groupadd agent-core
ych@devbox:~$ sudo useradd -m -s /bin/bash -G agent-common,agent-core agent-admin
ych@devbox:~$ sudo useradd -m -s /bin/bash -G agent-common,agent-core agent-dev
ych@devbox:~$ sudo useradd -m -s /bin/bash -G agent-common agent-test
ych@devbox:~$ id agent-admin
uid=1003(agent-admin) gid=1006(agent-admin) groups=1006(agent-admin),1004(agent-common),1005(agent-core)
ych@devbox:~$ id agent-dev
uid=1004(agent-dev) gid=1007(agent-dev) groups=1007(agent-dev),1004(agent-common),1005(agent-core)
ych@devbox:~$ id agent-test
uid=1005(agent-test) gid=1008(agent-test) groups=1008(agent-test),1004(agent-common)
ych@devbox:~$ getent group agent-common agent-core
agent-common:x:1004:agent-admin,agent-dev,agent-test
agent-core:x:1005:agent-admin,agent-dev
```

세 계정의 소속은 이렇게 갈린다.

| 계정 | 역할 | `agent-common` (공용) | `agent-core` (핵심) |
|---|---|---|---|
| `agent-admin` | 관리자 | O | **O** |
| `agent-dev` | 개발자 | O | O |
| `agent-test` | 테스터 | O | X |

`id agent-admin` 출력의 `1005(agent-core)`가 **관리자가 핵심 그룹에 속한다**는 확인이다.
반대로 `id agent-test`에는 `agent-core`가 없다. 이 한 칸 차이가 뒤에서 키 파일과 로그
디렉토리의 접근 여부를 가른다.

`-G`로 넣은 것은 보조 그룹이다. `useradd`는 계정 이름과 같은 기본 그룹을 따로 만들고
(`gid=1006(agent-admin)`), 거기에 보조 그룹을 더하는 식이다. 그래서 `groups=`에 세 개가 보인다.

실습에 쓰는 내 계정 `ych`는 이 두 그룹 어디에도 넣지 않았다. 역할별 권한이 제대로 갈렸는지
확인하려면 확인하는 쪽이 그 권한을 갖고 있으면 안 되기 때문이다.

### 5.2 sudoers 규칙 한 줄

`agent-admin`이 암호 없이 `sudo ufw status`만 쓸 수 있게 했다.

```
ych@devbox:~$ RULE='agent-admin ALL=(root) NOPASSWD: /usr/sbin/ufw status'
ych@devbox:~$ echo "$RULE" | sudo tee /etc/sudoers.d/agent-admin
agent-admin ALL=(root) NOPASSWD: /usr/sbin/ufw status
ych@devbox:~$ sudo chmod 0440 /etc/sudoers.d/agent-admin
ych@devbox:~$ ls -l /etc/sudoers.d/agent-admin
-r--r----- 1 root root 54 Dec 15 21:50 /etc/sudoers.d/agent-admin
ych@devbox:~$ sudo visudo -cf /etc/sudoers.d/agent-admin
/etc/sudoers.d/agent-admin: parsed OK
ych@devbox:~$ sudo visudo -cf /etc/sudoers
/etc/sudoers: parsed OK
/etc/sudoers.d/README: parsed OK
/etc/sudoers.d/agent-admin: parsed OK
```

`/etc/sudoers`를 직접 고치지 않고 `/etc/sudoers.d/` 아래 파일로 분리한 이유는 되돌리기 때문이다.
이 파일 하나만 지우면 원래대로 돌아가고, 문법이 깨져도 원본 `sudoers`는 멀쩡하다.
`sudoers` 문법이 깨지면 `sudo` 자체가 동작하지 않아서, 암호를 알아도 관리자 권한을 쓸 수 없는
상태가 된다. 그래서 `visudo -cf`로 **재시작 없이 문법만** 검사하는 단계를 반드시 거친다.
`-cf /etc/sudoers`로 검사하면 `sudoers.d` 아래 파일까지 한 번에 훑어 준다.

### 5.3 규칙이 좁게 걸렸는지 확인

```
ych@devbox:~$ sudo -u agent-admin sudo -n ufw status
Status: active

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW       Anywhere
15034/tcp                  ALLOW       Anywhere
20022/tcp (v6)             ALLOW       Anywhere (v6)
15034/tcp (v6)             ALLOW       Anywhere (v6)

ych@devbox:~$ sudo -u agent-admin sudo -n ufw status verbose
sudo: a password is required
ych@devbox:~$ sudo -u agent-admin sudo -n ufw disable
sudo: a password is required
```

`-n`은 "암호를 물어야 하면 묻지 말고 그냥 실패하라"는 옵션이라, 암호 없이 통과했는지를
그대로 보여준다. `ufw status`는 출력이 나왔고 `status verbose`와 `disable`은
`a password is required`로 막혔다.

`verbose`까지 막히는 것은 규칙에 명령과 인자를 `/usr/sbin/ufw status`로 **붙여서** 적었기
때문이다. 인자가 하나라도 다르면 다른 명령으로 본다. `agent-admin ALL=(root) NOPASSWD: /usr/sbin/ufw`
처럼 명령만 적었다면 `ufw disable`도 `ufw reset`도 암호 없이 됐을 것이다. 방화벽을 **읽기만**
허용하려던 의도와 달라진다.

---

## 6. 요구사항 4 — 디렉토리 권한 분리

기준 디렉토리는 `/home/agent-admin/agent-app`으로 정했다. 애플리케이션을 `agent-admin`
계정으로 실행하므로 그 계정의 홈 아래에 두는 쪽이 자연스럽다. 이 경로가 요구사항 5의
`AGENT_HOME` 값이 된다.

### 6.1 디렉토리 생성과 권한 부여

```
ych@devbox:~$ AH=/home/agent-admin/agent-app
ych@devbox:~$ ls -ld /home/agent-admin
drwxr-x--- 2 agent-admin agent-admin 4096 Dec 15 21:49 /home/agent-admin
ych@devbox:~$ sudo mkdir -p $AH/upload_files $AH/api_keys /var/log/agent-app
ych@devbox:~$ sudo chown agent-admin:agent-common $AH $AH/upload_files
ych@devbox:~$ sudo chown agent-admin:agent-core $AH/api_keys /var/log/agent-app
ych@devbox:~$ sudo chmod 0750 $AH
ych@devbox:~$ sudo chmod 2770 $AH/upload_files $AH/api_keys /var/log/agent-app
ych@devbox:~$ sudo chmod 0751 /home/agent-admin
ych@devbox:~$ ls -ld /home/agent-admin $AH
drwxr-x--x 3 agent-admin agent-admin  4096 Dec 15 21:53 /home/agent-admin
drwxr-x--- 4 agent-admin agent-common 4096 Dec 15 21:53 /home/agent-admin/agent-app
ych@devbox:~$ ls -ld $AH/upload_files $AH/api_keys /var/log/agent-app
ls: cannot access '/home/agent-admin/agent-app/upload_files': Permission denied
ls: cannot access '/home/agent-admin/agent-app/api_keys': Permission denied
drwxrws--- 2 agent-admin agent-core 4096 Dec 15 21:53 /var/log/agent-app
```

마지막 두 줄의 `Permission denied`는 실패가 아니라 **의도한 결과다.** 내 실습 계정 `ych`는
`agent-common`에도 `agent-core`에도 속하지 않는데, `agent-app`이 `0750`
(`drwxr-x---`, 그룹은 `agent-common`)이라 통과 권한이 없다. 역할 밖의 계정은 디렉토리 안을
들여다볼 수조차 없다는 확인이다. 이후 상태 확인은 `sudo ls -ld`로 했다.

### 6.2 홈 디렉토리를 0751로 연 이유

`useradd -m`이 만든 홈은 `drwxr-x---`(0750)이다. 소유자와 `agent-admin` 그룹만 통과할 수
있으므로, 이대로 두면 `agent-dev`와 `agent-test`는 `/home/agent-admin`을 통과하지 못해
그 아래 `upload_files`에 닿지 못한다. **경로는 맨 앞 디렉토리부터 차례로 `x`가 있어야
지나갈 수 있고**, 중간 한 칸만 막혀도 목적지 권한은 볼 기회조차 없다.

그래서 `0751`로 바꿨다. 끝자리 `1`은 "기타 사용자에게 통과(`x`)만 주고 읽기(`r`)는 주지
않는다"는 뜻이다. 통과는 되지만 `ls /home/agent-admin`으로 목록을 뽑을 수는 없으므로,
아래에 무엇이 있는지 이름을 아는 쪽만 지나갈 수 있다. `0755`로 열면 홈 안의 파일 이름이 모두
보이므로 필요 이상이다. 더 좁히려면 홈의 그룹을 `agent-common`으로 바꾸고 `0750`으로 두는
방법도 있는데, 그러면 계정의 홈 소유 그룹이 역할 그룹으로 바뀌어 홈의 성격이 모호해져서
통과 권한만 여는 쪽을 택했다.

### 6.3 세 디렉토리의 권한 구분

```
ych@devbox:~$ AH=/home/agent-admin/agent-app
ych@devbox:~$ sudo ls -ld $AH $AH/upload_files $AH/api_keys /var/log/agent-app
drwxr-x---  4 agent-admin agent-common 4096 Dec 16 05:38 /home/agent-admin/agent-app
drwxrws---  2 agent-admin agent-core   4096 Dec 15 21:58 /home/agent-admin/agent-app/api_keys
drwxrws---+ 2 agent-admin agent-common 4096 Dec 15 22:01 /home/agent-admin/agent-app/upload_files
drwxrws---  2 agent-admin agent-core   4096 Dec 16 05:38 /var/log/agent-app
```

(시각이 서로 다른 것은 이 목록을 요구사항 6까지 끝낸 뒤 다시 뽑았기 때문이다. 기준
디렉토리는 실행 파일을 넣으면서, 로그 디렉토리는 애플리케이션이 로그를 쓰면서 갱신됐다.)

| 디렉토리 | 소유자:그룹 | 권한 | 누가 쓸 수 있나 |
|---|---|---|---|
| `agent-app` (기준) | `agent-admin:agent-common` | `0750` | 통과·목록만. 세 역할 모두 통과 |
| `upload_files` | `agent-admin:agent-common` | `2770` | 세 역할 모두 (단 `agent-test`는 접근 제어 목록으로 읽기만) |
| `api_keys` | `agent-admin:agent-core` | `2770` | `agent-admin`, `agent-dev` |
| `/var/log/agent-app` | `agent-admin:agent-core` | `2770` | `agent-admin`, `agent-dev` |

권한의 맨 앞 `2`는 setgid다. `ls`에 `drwxrws---`처럼 그룹 자리에 `s`로 보인다. 이걸 붙이면
그 디렉토리 안에 새로 생기는 파일의 그룹이 **만든 사람의 기본 그룹이 아니라 디렉토리의 그룹**이
된다. 안 붙이면 `agent-dev`가 올린 파일은 그룹이 `agent-dev`가 되어서, 같은 공용 디렉토리에
있어도 `agent-admin`이 그룹 권한으로 손대지 못한다. 공용 디렉토리에는 사실상 필수다.

`other`를 `---`로 비운 이유는 역할 그룹 밖의 계정(내 실습 계정 `ych`를 포함해)에 아무것도
주지 않기 위해서다.

### 6.4 접근 제어 목록으로 테스터만 읽기 전용

```
ych@devbox:~$ sudo getfacl $AH/upload_files
getfacl: Removing leading '/' from absolute path names
# file: home/agent-admin/agent-app/upload_files
# owner: agent-admin
# group: agent-common
# flags: -s-
user::rwx
group::rwx
other::---

ych@devbox:~$ sudo setfacl -m u:agent-test:r-x $AH/upload_files
ych@devbox:~$ sudo setfacl -m d:u:agent-test:r-x $AH/upload_files
ych@devbox:~$ sudo getfacl $AH/upload_files
getfacl: Removing leading '/' from absolute path names
# file: home/agent-admin/agent-app/upload_files
# owner: agent-admin
# group: agent-common
# flags: -s-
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

ych@devbox:~$ sudo ls -ld $AH/upload_files
drwxrws---+ 2 agent-admin agent-common 4096 Dec 15 21:53 /home/agent-admin/agent-app/upload_files
```

설정 후 `ls -ld`의 권한 끝에 `+`가 붙었다. 접근 제어 목록이 걸린 디렉토리라는 표시다.
`ls -l`만 봐서는 `+` 하나뿐이고 내용은 모르기 때문에, 확인에는 `getfacl`을 써야 한다.

두 번째 `setfacl`에 붙인 `d:`가 기본(default) 항목이다. 첫 줄만 넣으면 **지금 있는 디렉토리**에만
적용되고, 그 안에 나중에 생기는 파일에는 이어지지 않는다. `d:`로 넣어 두면 새로 만들어지는
파일이 그 항목을 물려받는다. 아래 6.5의 마지막 출력이 그 증거다.

### 6.5 역할별 접근 확인

```
ych@devbox:/$ sudo -u agent-dev ls -l $AH/upload_files
total 0
ych@devbox:/$ sudo -u agent-dev touch $AH/upload_files/dev-note.txt
ych@devbox:/$ sudo -u agent-test ls -l $AH/upload_files
total 0
-rw-rw----+ 1 agent-dev agent-common 0 Dec 15 21:55 dev-note.txt
ych@devbox:/$ sudo -u agent-test touch $AH/upload_files/test-note.txt
touch: cannot touch '/home/agent-admin/agent-app/upload_files/test-note.txt': Permission denied
ych@devbox:/$ sudo -u agent-test ls -l $AH/api_keys
ls: cannot open directory '/home/agent-admin/agent-app/api_keys': Permission denied
ych@devbox:/$ sudo -u agent-test ls -l /var/log/agent-app
ls: cannot open directory '/var/log/agent-app': Permission denied
ych@devbox:/$ sudo -u agent-dev ls -l /var/log/agent-app
total 0
ych@devbox:/$ sudo -u agent-dev touch /var/log/agent-app/dev.log
ych@devbox:/$ sudo getfacl --omit-header $AH/upload_files/dev-note.txt
getfacl: Removing leading '/' from absolute path names
user::rw-
user:agent-test:r-x		#effective:r--
group::rwx			#effective:rw-
mask::rw-
other::---
```

정리하면 이렇다.

| 계정 | `upload_files` 읽기 | `upload_files` 쓰기 | `api_keys` | `/var/log/agent-app` |
|---|---|---|---|---|
| `agent-dev` (핵심 그룹) | O | O | O | O |
| `agent-test` (공용 그룹만) | O | **X** | **X** | **X** |

`dev-note.txt`는 `agent-dev`가 만든 파일인데 그룹이 `agent-common`이다(setgid가 한 일).
권한 끝의 `+`와 `getfacl` 출력을 보면 **내가 이 파일에는 아무 설정도 하지 않았는데**
`user:agent-test:r-x` 항목이 들어 있다. 디렉토리에 걸어 둔 기본 항목이 따라붙은 것이다.
`#effective:r--`는 파일의 mask가 `rw-`라서 실제로 유효한 권한은 읽기뿐이라는 표시다
(파일에 실행 권한은 어차피 필요 없다).

### 6.6 그룹 권한만으로 `agent-test`를 떼어낼 수 없는 이유

디렉토리 하나에 붙일 수 있는 소유권은 **사용자 한 명, 그룹 하나, 나머지 전부** 세 칸뿐이다.
`upload_files`는 공용 자료 디렉토리라 세 역할이 모두 들어와야 하므로 그룹 칸은
`agent-common`이고 권한은 `rwx`여야 한다. 그런데 `agent-test`도 그 그룹의 구성원이라
같은 `rwx`를 그대로 받는다. 세 칸 안에서는 "그룹 구성원이지만 이 한 명만 읽기"를 표현할 자리가
없다.

그룹만으로 해결하려면 이런 식인데 둘 다 문제가 있다.

1. **`agent-test`를 `agent-common`에서 뺀다** — 미션이 요구한 "세 계정을 모두 공용 그룹에 넣는다"를
   어기게 되고, 읽기 권한은 `other` 칸으로 줘야 해서 역할 밖 계정에까지 열린다.
2. **쓰기용 그룹을 하나 더 만든다**(`agent-admin`과 `agent-dev`만 넣어서) — 동작은 하지만
   "쓸 수 있는 사람 조합"이 바뀔 때마다 그룹을 새로 만들어야 한다. 계정 하나를 예외로 두려고
   그룹 구조 전체를 바꾸는 셈이다.

접근 제어 목록은 **기존 소유권·그룹 구조를 그대로 둔 채 계정 하나에 대한 예외만 덧붙인다.**
`user:agent-test:r-x` 한 줄로 끝나고, 되돌릴 때도 `setfacl -x u:agent-test`로 그 줄만 지우면
그룹 구성은 손대지 않은 채 원래대로 돌아간다. 그룹이 "역할 묶음"을 표현한다면 접근 제어 목록은
"그 묶음 안의 예외"를 표현한다고 이해했다.

---

## 7. 요구사항 5 — 환경 변수와 키 파일 구성

### 7.1 환경 변수 4종

| 변수 | 값 | 비고 |
|---|---|---|
| `AGENT_HOME` | `/home/agent-admin/agent-app` | 요구사항 4의 기준 디렉토리 |
| `AGENT_PORT` | `15034` | 방화벽에서 허용한 두 포트 중 하나 |
| `AGENT_UPLOAD_DIR` | `/home/agent-admin/agent-app/upload_files` | 공용 자료 디렉토리 |
| `AGENT_KEY_PATH` | `/home/agent-admin/agent-app/api_keys` | **키 파일이 든 디렉토리** |

`AGENT_KEY_PATH`는 `secret.key` 파일이 아니라 그 파일이 들어 있는 **디렉토리**를 가리킨다.
미션 설명에 파일 경로를 넣으면 애플리케이션이 시작하지 않는다고 되어 있어서 디렉토리로 맞췄다.
이름만 보면 키 파일 경로로 읽히기 쉬운 자리다.

```
ych@devbox:~$ P=/home/agent-admin/.agent_env
ych@devbox:~$ echo "export AGENT_HOME=$AH" | sudo -u agent-admin tee $P
export AGENT_HOME=/home/agent-admin/agent-app
ych@devbox:~$ echo "export AGENT_PORT=15034" | sudo -u agent-admin tee -a $P
export AGENT_PORT=15034
ych@devbox:~$ echo "export AGENT_UPLOAD_DIR=$AH/upload_files" | sudo -u agent-admin tee -a $P
export AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
ych@devbox:~$ echo "export AGENT_KEY_PATH=$AH/api_keys" | sudo -u agent-admin tee -a $P
export AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
```

네 줄을 `~/.agent_env` 한 파일에 모았다. 되돌릴 때 이 파일을 지우고 불러오는 줄만 빼면
되기 때문에, 프로파일 여기저기에 흩어 두는 것보다 정리가 쉽다.

### 7.2 "새 셸을 열어도 읽히게" — `.bashrc`만으로는 안 됐다

처음에는 `~/.bashrc`에만 불러오는 줄을 넣었다. 그런데 확인해 보니 변수가 없었다.

```
ych@devbox:~$ sudo -u agent-admin bash -lc 'env | grep AGENT_'
SUDO_COMMAND=/usr/bin/bash -lc env | grep AGENT_
```

걸린 것은 `SUDO_COMMAND` 한 줄뿐이다(`grep AGENT_`가 자기 명령줄에 걸렸다). 원인은
`.bashrc` 맨 앞에 있었다.

```
ych@devbox:~$ head -5 /home/agent-admin/.bashrc
# ~/.bashrc: executed by bash(1) for non-login shells.
# see /usr/share/doc/bash/examples/startup-files (in the package bash-doc)
# for examples

# If not running interactively, don't do anything
```

주석 그대로 `.bashrc`는 **대화형 셸**용이고, 비대화형이면 그 아래에서 `return`으로 빠져나간다.
파일 끝에 넣은 줄은 실행될 기회가 없다. 애플리케이션을 `bash -c`처럼 비대화형으로 실행하면
변수가 비어 있게 된다.

그래서 로그인 셸이 읽는 `~/.profile`에도 같은 줄을 넣었다.

```
ych@devbox:~$ echo ". ~/.agent_env" | sudo -u agent-admin tee -a /home/agent-admin/.profile
. ~/.agent_env
ych@devbox:~$ sudo -u agent-admin cat /home/agent-admin/.agent_env
export AGENT_HOME=/home/agent-admin/agent-app
export AGENT_PORT=15034
export AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
export AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
ych@devbox:~$ sudo -u agent-admin bash -lc 'env | grep ^AGENT_'
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
ych@devbox:~$ sudo -u agent-admin bash -ic 'env | grep ^AGENT_'
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
```

`-lc`(로그인 셸)와 `-ic`(대화형 셸) 양쪽에서 네 개가 모두 보인다. 두 경로를 다 거는 이유는
셸이 어떤 설정 파일을 읽는지가 셸의 종류마다 다르기 때문이다. SSH로 접속하면 로그인 셸이라
`.profile`을, 접속한 뒤 `bash`를 한 번 더 치면 대화형 비로그인 셸이라 `.bashrc`를 읽는다.
`grep`을 `^AGENT_`로 바꾼 것은 위에서 `SUDO_COMMAND`가 섞여 나왔기 때문이다.

### 7.3 키 파일

키 값이 화면과 기록에 남지 않도록 `read -rs`로 입력받아 파일에 썼다. `-s`는 입력을
에코하지 않는 옵션이라, `sudo` 암호를 칠 때와 마찬가지로 세션 로그에 값이 남지 않는다.

```
ych@devbox:~$ read -rs KEY
ych@devbox:~$ printf '%s\n' "$KEY" | sudo tee $AH/api_keys/secret.key > /dev/null
ych@devbox:~$ unset KEY
ych@devbox:~$ sudo chown agent-admin:agent-core $AH/api_keys/secret.key
ych@devbox:~$ sudo chmod 0640 $AH/api_keys/secret.key
ych@devbox:~$ sudo ls -l $AH/api_keys/secret.key
-rw-r----- 1 agent-admin agent-core 19 Dec 15 21:58 /home/agent-admin/agent-app/api_keys/secret.key
ych@devbox:~$ sudo wc -lc $AH/api_keys/secret.key
 1 19 /home/agent-admin/agent-app/api_keys/secret.key
```

`read` 다음 줄에 값을 쳤는데 로그에는 명령만 남고 값은 보이지 않는다. 파일이 한 줄
19바이트라는 것만 `wc -lc`로 확인했다(값을 찍지 않고 "한 줄 들어갔다"를 보는 방법이다).
`tee`의 출력도 `> /dev/null`로 버려 화면에 내용이 뜨지 않게 했다.

넣은 값은 미션이 지정한 실습용 시험 값이고, 그 값이 맞게 들어갔다는 확인은
애플리케이션 쪽에서 받았다 — 실행 점검 3단계가
`Verified 'secret.key' with correct key string.`으로 통과한다(8.2절). 값 자체를 여기 적지
않고도 "맞는 값이 맞는 자리에 있다"가 증명되는 셈이다.

권한은 `0640`이다. 소유자는 읽고 쓰고, `agent-core` 그룹은 읽기만, 나머지는 없음.
애플리케이션은 키를 읽기만 하면 되므로 그룹에 쓰기를 줄 이유가 없다.

### 7.4 키 파일 접근 확인

```
ych@devbox:~$ sudo -u agent-test cat $AH/api_keys/secret.key
cat: /home/agent-admin/agent-app/api_keys/secret.key: Permission denied
ych@devbox:~$ sudo -u agent-dev wc -c $AH/api_keys/secret.key
19 /home/agent-admin/agent-app/api_keys/secret.key
ych@devbox:~$ sudo -u agent-admin test -r $AH/api_keys/secret.key && echo "agent-admin 읽기 가능"
agent-admin 읽기 가능
```

핵심 그룹이 아닌 `agent-test`는 거부되고, 핵심 그룹인 `agent-dev`와 `agent-admin`은 읽을 수
있다. `agent-dev` 쪽은 `cat` 대신 `wc -c`를 썼다. 읽을 수 있다는 것만 확인하면 되고
내용을 화면에 뿌릴 이유가 없기 때문이다. `agent-admin`은 아예 `test -r`로 읽기 권한
여부만 물었다.

여기서 거부가 두 겹이라는 점도 알아 둘 만하다. `agent-test`는 `api_keys` 디렉토리를 통과할
권한부터 없고(디렉토리가 `2770`, 그룹은 `agent-core`), 설령 통과하더라도 파일 자체가
`0640`에 그룹이 `agent-core`라 막힌다. 디렉토리와 파일 어느 한쪽만 조여도 뚫리지 않지만,
둘 다 조여 두면 디렉토리 권한을 실수로 푼 날에도 파일이 버틴다.

---

## 8. 요구사항 6 — 애플리케이션 실행 점검

미션과 함께 제공된 애플리케이션은 시작할 때 다섯 가지를 스스로 점검하고, 다섯 개가 모두
통과해야 `Agent READY`를 출력하고 포트 15034를 연다. 앞의 요구사항 1~5가 제대로 걸렸는지를
사람이 아니라 프로그램이 확인해 주는 셈이다.

| 점검 단계 | 보는 것 | 대응하는 요구사항 |
|---|---|---|
| `[1/5]` 실행 계정 | root가 아닌 계정으로 실행됐는지 | 요구사항 6 (일반 계정 실행) |
| `[2/5]` 환경 변수 | `AGENT_HOME`·`AGENT_PORT`·`AGENT_UPLOAD_DIR`·`AGENT_KEY_PATH` 4종 | 요구사항 5 |
| `[3/5]` 필수 파일 | 키 파일(`secret.key`)이 있고 내용이 맞는지 | 요구사항 5 |
| `[4/5]` 포트 | 15034를 쓸 수 있는지 | 요구사항 5 (포트 고정), 요구사항 2 (허용 규칙) |
| `[5/5]` 로그 디렉토리 | `/var/log/agent-app`에 쓸 수 있는지 | 요구사항 4 |

### 8.1 실행 파일 배치

제공 자료에는 실행 파일이 두 종(`agent-app-linux-x86`, `agent-app-linux-arm64`) 들어 있다.
이 서버는 `uname -m`이 `aarch64`이므로 arm64 쪽을 골랐다. 호스트에서 컨테이너 안
`$AGENT_HOME` 바로 아래로 넣은 뒤(`docker cp`), 서버 안에서 소유자와 권한을 맞췄다.

```
ych@devbox:~$ sudo -v
[sudo] password for ych:
ych@devbox:~$ uname -m
aarch64
ych@devbox:~$ sudo ls -l /home/agent-admin/agent-app/
total 7372
-rw-r--r--  1 root        root         7537848 Dec 31  2024 agent-app-linux-arm64
drwxrws---  2 agent-admin agent-core      4096 Dec 15 21:58 api_keys
drwxrws---+ 2 agent-admin agent-common    4096 Dec 15 22:01 upload_files
ych@devbox:~$ sudo chown agent-admin:agent-common /home/agent-admin/agent-app/agent-app-linux-arm64
ych@devbox:~$ sudo chmod 750 /home/agent-admin/agent-app/agent-app-linux-arm64
ych@devbox:~$ sudo ls -l /home/agent-admin/agent-app/agent-app-linux-arm64
-rwxr-x--- 1 agent-admin agent-common 7537848 Dec 31  2024 /home/agent-admin/agent-app/agent-app-linux-arm64
```

권한을 `750`으로 준 이유는 이 파일도 다른 디렉토리와 같은 기준을 따르게 하려는 것이다.
소유자(`agent-admin`)만 실행하고, 공용 그룹(`agent-common`)은 읽기와 실행까지, 그 밖은
아무것도 못 한다. 기타 권한을 0으로 두면 역할 그룹 밖의 계정(`ych` 등)은 파일 존재는 알아도
실행할 수 없다.

### 8.2 `agent-admin` 계정으로 실행 — 5단계 통과

`ych`에서 `sudo -u agent-admin -i`로 전환했다. `-i`를 붙여 로그인 셸로 들어가야 7.2절에서
`~/.profile`에 넣어 둔 `. ~/.agent_env`가 읽혀 환경 변수 4종이 서는다. 실행은 백그라운드(`&`)로
걸어 같은 화면에서 프로세스 목록과 리슨 상태까지 확인했다.

```
ych@devbox:~$ sudo -v
[sudo] password for ych:
ych@devbox:~$ sudo -u agent-admin -i
agent-admin@devbox:~$ whoami
agent-admin
agent-admin@devbox:~$ printenv | grep ^AGENT_
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
agent-admin@devbox:~$ cd $AGENT_HOME
agent-admin@devbox:~/agent-app$ ./agent-app-linux-arm64 &
[1] 5158
agent-admin@devbox:~/agent-app$ >>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1003)
[2/5] Verifying Environment Variables     [OK]
   ... All required Envs correct
[3/5] Checking Required Files             [OK]
   ... Verified 'secret.key' with correct key string.
[4/5] Checking Port Availability          [OK]
   ... Port 15034 is available.
[5/5] Verifying Log Permission            [OK]
   ... Log directory is writable: /var/log/agent-app
------------------------------------------------------------
All Boot Checks Passed!
Agent READY
2026-12-16 05:40:48,932 [INFO] [SafetyGuard] Process priority lowered (nice=10).
2026-12-16 05:40:48,932 [INFO] Agent listening at port 15034
2026-12-16 05:40:48,932 [INFO] === Agent Worker Started ===
2026-12-16 05:40:48,932 [INFO]    > Cycle: 0 -> 256MB/Lv10 -> 0
2026-12-16 05:40:48,932 [INFO] --- Step Info: Mode=UP, CPU Lv=1, Mem=0MB ---
2026-12-16 05:40:48,934 [INFO] [Memory] Increasing... (+25 MB) Total: 25 MB
2026-12-16 05:40:48,934 [INFO] [CPU] Occupy core for 1s (Level 1)
2026-12-16 05:40:50,935 [INFO] --- Step Info: Mode=UP, CPU Lv=2, Mem=25MB ---
2026-12-16 05:40:50,941 [INFO] [Memory] Increasing... (+25 MB) Total: 50 MB
2026-12-16 05:40:50,942 [INFO] [CPU] Occupy core for 2s (Level 2)
2026-12-16 05:40:53,948 [INFO] --- Step Info: Mode=UP, CPU Lv=3, Mem=50MB ---
2026-12-16 05:40:53,954 [INFO] [Memory] Increasing... (+25 MB) Total: 75 MB
2026-12-16 05:40:53,954 [INFO] [CPU] Occupy core for 3s (Level 3)
```

`Agent READY` 다음부터는 애플리케이션이 일을 시작하면서 찍는 로그다. 2초 간격으로 계속
나오기 때문에 아래 명령들의 프롬프트 사이에 섞여 들어온다. 백그라운드로 돌린 프로그램의
출력이 같은 터미널로 오는 것이라, 중간에 명령 줄이 프롬프트 없이 단독으로 보이는 자리가 있다.

### 8.3 프로세스 둘과 리슨 상태

```
ps -u agent-admin -o pid,ppid,stat,cmd
    PID    PPID STAT CMD
   5147    5146 S    -bash
   5158    5147 S    ./agent-app-linux-arm64
   5159    5158 SN   ./agent-app-linux-arm64
   5160    5147 R+   ps -u agent-admin -o pid,ppid,stat,cmd
agent-admin@devbox:~/agent-app$ ss -tln | grep -E "State|15034"
State  Recv-Q Send-Q Local Address:Port  Peer Address:PortProcess
LISTEN 0      1            0.0.0.0:15034      0.0.0.0:*
```

애플리케이션 줄은 `5158`과 `5159` 둘이다. `5158`이 본 프로세스이고 `5159`는 그 자식(`PPID`가
5158)인 작업 프로세스로, 상태 문자가 `SN`인 것은 `N`(낮은 우선순위)이 붙었다는 뜻이다.
실행 직후 로그에 나온 `[SafetyGuard] Process priority lowered (nice=10)`과 맞는다.

나머지 두 줄은 애플리케이션이 아니다. `-bash`는 `sudo -u agent-admin -i`로 들어간 로그인 셸,
`ps` 자신은 방금 친 명령이다. 둘 다 같은 계정 소유라 목록에 함께 잡히므로 애플리케이션 줄만
센다. 반대로 `-u agent-admin`을 빼고 전체를 세면 `sudo` 프로세스(root 소유)까지 걸려서
"둘"이라는 숫자 자체가 흔들린다.

포트는 `0.0.0.0:15034`로 리슨한다. 특정 주소가 아니라 `0.0.0.0`이므로 루프백뿐 아니라 바깥
인터페이스로 들어오는 연결도 받는다. 이 포트를 4.2절에서 방화벽에 열어 뒀고, 보너스 기록
(`bonus.md`)에서 규칙을 뺐을 때 바깥에서 타임아웃이 나는 것으로 그 규칙이 실제로 작동함을
확인했다.

확인이 끝난 뒤 작업을 멈췄다. 본 프로세스를 끝내면 자식까지 함께 사라진다.

```
kill %1
agent-admin@devbox:~/agent-app$ ps -u agent-admin -o pid,ppid,stat,cmd
    PID    PPID STAT CMD
   5147    5146 S    -bash
   5163    5147 R+   ps -u agent-admin -o pid,ppid,stat,cmd
[1]+  Terminated              ./agent-app-linux-arm64
agent-admin@devbox:~/agent-app$ exit
logout
```

### 8.4 점검이 멈추는 화면 — 어느 요구사항을 다시 볼지 알려 준다

통과 화면만 보면 다섯 단계가 무엇을 보는지 알기 어려워서, 일부러 두 가지를 깨뜨려 봤다.

**포트가 이미 쓰이는 경우 — `[4/5]`에서 멈춘다.** 애플리케이션을 하나 띄워 둔 채로 같은 것을
한 번 더 실행했다.

```
agent-admin@devbox:~/agent-app$ ./agent-app-linux-arm64 > /dev/null 2>&1 &
[1] 5189
agent-admin@devbox:~/agent-app$ ./agent-app-linux-arm64
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1003)
[2/5] Verifying Environment Variables     [OK]
   ... All required Envs correct
[3/5] Checking Required Files             [OK]
   ... Verified 'secret.key' with correct key string.
[4/5] Checking Port Availability          [FAIL]
   >>> Port 15034 is already in use.
[5/5] Verifying Log Permission            [FAIL]
   >>> Skipped due to previous critical failure.
--------------------------------------------------
System Boot Failed. Process Terminated.
```

4단계에서 걸리면 5단계는 검사하지 않고 `Skipped due to previous critical failure.`로 넘어간다.
즉 `[FAIL]`이 두 줄이어도 원인은 처음 걸린 한 곳이다. 멈춘 단계가 4번이면 포트를 보라는
뜻이므로, 이미 떠 있는 프로세스가 있는지(`ss -tln`, `ps`) 또는 `AGENT_PORT` 값이 다른 서비스와
겹치지 않는지를 확인하면 된다.

**root로 실행한 경우 — `[1/5]`에서 멈춘다.**

```
ych@devbox:~$ sudo /home/agent-admin/agent-app/agent-app-linux-arm64
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [FAIL]
   >>> Error: Running as 'root' is forbidden.
[2/5] Verifying Environment Variables     [FAIL]
   >>> Skipped due to previous critical failure.
[3/5] Checking Required Files             [FAIL]
   >>> Skipped due to previous critical failure.
[4/5] Checking Port Availability          [FAIL]
   >>> Skipped due to previous critical failure.
[5/5] Verifying Log Permission            [FAIL]
   >>> Skipped due to previous critical failure.
--------------------------------------------------
System Boot Failed. Process Terminated.
```

애플리케이션 쪽에서 root 실행을 막아 둔 것이다. 이 미션에서 SSH의 root 원격 로그인을 끈 것과
방향이 같다 — 권한이 가장 큰 계정으로 평소 작업을 하지 않는다는 원칙이 서버 설정과
애플리케이션 양쪽에 걸려 있다.

정리하면 멈춘 단계가 돌아가 볼 자리를 가리킨다. 1번은 실행 계정, 2·3번은 요구사항 5(환경
변수와 키 파일), 4번은 포트, 5번은 요구사항 4(로그 디렉토리 권한)다.

---

## 9. 선택과 판단의 이유

미션이 직접 작성하라고 한 세 가지를 한곳에 모았다. 평가 때 설명해야 하는 항목도 함께 적는다.

### 9.1 방화벽 도구를 UFW로 고른 이유

상세한 설명은 [4.1절](#41-방화벽-도구로-ufw를-고른-이유)에 있다. 요지는 세 가지다.

1. 실습 환경이 컨테이너라서 firewalld는 **애초에 뜨지 않는다.** firewalld는 systemd가 띄우는
   데몬에 D-Bus로 명령을 보내는 구조인데, 이 컨테이너는 PID 1이 systemd가 아니다.
2. 이번 정책이 "포트 두 개만 열기"로 단순해서, 규칙 한 줄이 명령 한 줄에 대응하는 UFW가 맞다.
   firewalld의 zone 구조는 인터페이스가 하나뿐인 서버에는 개념이 하나 더 얹히는 셈이다.
3. 되돌리기가 대칭이다. `allow`로 넣고 `delete allow`로 뺀다. 되돌리기 절차를 미리 적어 둬야
   하는 과제에서는 이 단순함 자체가 안전장치다.

고르지 않은 firewalld는 미션 지침대로 설치하지 않았다. 따라서 "컨테이너에서 firewalld가
안 선다"는 직접 확인한 것이 아니라 구조상의 판단이다.

### 9.2 경로를 절대 경로로 적은 이유

환경 변수 네 개 중 셋이 경로이고, 전부 `/`로 시작하는 절대 경로로 고정했다.

**첫째, 상대 경로는 "어디서 실행했는가"에 따라 가리키는 곳이 바뀐다.** `upload_files`라고만
적으면 현재 디렉토리 기준이 된다. 같은 명령을 홈에서 실행하면 `/home/agent-admin/upload_files`,
`/tmp`에서 실행하면 `/tmp/upload_files`를 찾는다. 사람이 손으로 실행할 때는 보통 같은 자리에서
하니 문제가 안 드러나다가, 나중에 자동 실행으로 돌리거나 다른 계정으로 실행하는 순간
현재 디렉토리가 달라져 엉뚱한 곳을 가리킨다.

**둘째, 이번 과제의 권한 설계가 경로에 묶여 있다.** `upload_files`는 공용 그룹,
`api_keys`는 핵심 그룹으로 접근 범위를 나눴는데, 이 구분은 그 경로에 있는 디렉토리에 붙은
것이다. 경로가 다른 곳을 가리키면 권한이 전혀 다른(또는 아무 제한도 없는) 디렉토리에 쓰게 된다.
권한을 아무리 정확히 걸어도 가리키는 곳이 틀리면 의미가 없다.

**셋째, `~`도 안전하지 않다.** `~`는 `HOME` 값에 따라 풀리는데, `sudo -u`나 `su`로 계정을
바꿔 실행하면 `HOME`이 바뀌거나 그대로 남는 경우가 섞인다. 실제로 이번에도 애플리케이션을
`agent-admin`으로 실행하기 때문에, 내 계정의 `~`와 실행 계정의 `~`가 다르다.

**넷째, 검증이 가능해진다.** 수행 내역서에 적힌 경로를 그대로 복사해 `ls -ld`나 `getfacl`에
넣으면 누구나 같은 결과를 볼 수 있다. 상대 경로로 적어 두면 "어느 디렉토리에서 실행한
명령인지"까지 같이 적어야 재현이 된다.

### 9.3 키 값을 기록에서 제외한 이유

키 파일에 넣은 값은 이 문서 어디에도 적지 않았고, 명령 기록에도 남지 않게 `read -rs`로
입력받았다. 확인은 `wc -lc`로 "한 줄 19바이트"라는 것만 봤다.

**첫째, 이 문서는 GitHub 저장소로 공개된다.** 실습용 시험 값이라 유출돼도 피해는 없지만,
문제는 값이 아니라 습관이다. "수행 내역서에 키를 적는다"가 몸에 배면 운영 서버에서도 같은
형태로 적게 된다. 실습에서 그 자리를 비워 두는 연습을 해 두는 쪽이 맞다.

**둘째, 한 번 올린 기록은 지우기 어렵다.** 문서에서 값을 지워도 커밋 히스토리에는 남는다.
히스토리를 고쳐 쓰려면 저장소를 강제로 다시 써야 하고, 그 사이 누군가 받아 갔다면 그마저
소용이 없다. 애초에 넣지 않는 것이 유일하게 확실한 방법이다.

**셋째, 값을 몰라도 검증에 지장이 없다.** 이 과제에서 증명해야 하는 것은 "키 파일이 있고,
권한이 핵심 그룹까지로 좁혀져 있고, 애플리케이션이 그 경로를 읽어 점검을 통과한다"는 세 가지다.
셋 다 값과 무관하다. 실제로 핵심 그룹이 아닌 `agent-test`의 접근이 거부되는 것도,
`agent-dev`가 읽을 수 있는 것도 값을 화면에 띄우지 않고 확인했다.

**넷째, 키는 바뀌는 값이다.** 운영에서 키는 주기적으로 교체한다. 문서에 박아 두면 교체하는
순간 문서가 틀린 정보를 담게 되고, 문서를 믿고 따라 한 사람이 엉뚱한 값을 쓰게 된다.
경로 변수(`AGENT_KEY_PATH`)로만 가리키면 값이 바뀌어도 문서는 계속 맞다.

### 9.4 환경 변수로 경로와 포트를 고정하지 않으면 달라지는 것

(평가 때 설명할 수 있도록 정리해 둔 항목이다.)

고정하지 않으면 같은 값이 실행 명령, 스크립트, 문서 여기저기에 흩어진다. 그러면 세 가지가
달라진다.

1. **고칠 자리가 여러 곳이 된다.** 기준 디렉토리를 옮기면 그 경로를 적어 둔 모든 자리를 찾아
   고쳐야 하고, 하나를 빠뜨리면 그 자리만 옛 경로를 본다. 변수로 모아 두면 `~/.agent_env`
   한 파일만 고치면 된다.
2. **포트가 방화벽 정책과 어긋나도 모른다.** 애플리케이션이 여는 포트와 방화벽이 허용한 포트는
   서로 다른 곳에 적혀 있다. `AGENT_PORT=15034`로 한 번 정해 두면 둘이 같은 값을 본다는 근거가
   생긴다. 따로 적어 두면 한쪽만 바뀌어도 눈치채기 어렵고, 증상은 "앱은 떴는데 밖에서 안 된다"로
   나타나 원인을 찾기 번거롭다.
3. **설정 누락을 실행 전에 잡을 수 없다.** 이 애플리케이션은 시작할 때 환경 변수 4종이
   설정됐는지 스스로 점검하고, 빠져 있으면 거기서 멈춘다. 값을 실행 명령에 직접 적는 방식이면
   "변수가 비었다"는 점검이 성립하지 않아서, 앱이 뜬 뒤 엉뚱한 경로를 읽는 것을 나중에야 알게 된다.

---

## 10. 점검 체크리스트

미션이 "체크리스트로 확인하는 결과물"로 열거한 항목이 이 문서에 들어 있는지 확인하는 표다.
세 열은 **항목 / 확인 명령어 / 결과**이고, 결과 칸에는 통과라고 적은 근거가 된 출력과 그
출력이 실린 절 번호를 함께 적었다. 모든 항목의 출력은 이 문서 본문에 원문 그대로 있다.

### 10.1 접속 보안 — 요구사항 1

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| SSH 포트가 20022로 설정됐다 | `sudo sshd -T \| grep -E "^port\|^permitrootlogin"` | 통과 — `port 20022` (3.3절) |
| 설정 파일을 백업해 뒀다 | `ls -l /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.20261216` | 통과 — 원본과 같은 크기·시각의 백업 1개 (3.1절) |
| 설정 파일 문법에 문제가 없다 | `sudo sshd -t && echo "문법 검사 통과"` | 통과 — `문법 검사 통과` (3.2절) |
| 20022 포트가 실제로 리슨 중이다 | `ss -tlnH \| grep 20022` | 통과 — `0.0.0.0:20022`와 `[::]:20022` 두 줄 (3.3절) |
| 22번 포트는 더 이상 리슨하지 않는다 | `ss -tlnH` | 통과 — 목록에 22번이 없다 (3.2절) |
| root 원격 로그인이 차단됐다 (설정값) | `sudo sshd -T \| grep ^permitrootlogin` | 통과 — `permitrootlogin no` (3.3절) |
| root 원격 로그인이 차단됐다 (실제 시도) | `ssh -p 20022 -o PreferredAuthentications=password -o NumberOfPasswordPrompts=1 root@localhost` | 통과 — `Permission denied (publickey,password).`, 종료 코드 255 (3.4절) |
| 포트를 바꾸는 동안 접속이 끊기지 않았다 | 22번으로 접속한 `pts/1`에서 `tty`·`echo` 계속 실행 | 통과 — 포트 변경·sshd 재시작 후에도 같은 세션에서 명령이 실행됨 (3.2절) |

### 10.2 방화벽 정책 — 요구사항 2

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 방화벽이 활성 상태다 | `sudo ufw status verbose` | 통과 — `Status: active` (4.3절) |
| 들어오는 연결의 기본 정책이 차단이다 | `sudo ufw status verbose` | 통과 — `Default: deny (incoming), allow (outgoing), deny (routed)` (4.3절) |
| 허용한 포트가 20022/tcp와 15034/tcp 둘뿐이다 | `sudo ufw status verbose` | 통과 — 네 줄이지만 포트는 두 개 (`(v6)` 두 줄은 같은 포트의 IPv6) (4.3절) |
| 규칙이 커널에 실제로 들어갔다 | `sudo iptables -S ufw-user-input` | 통과 — `--dport 20022 -j ACCEPT`, `--dport 15034 -j ACCEPT` 두 줄만 (4.4절) |
| 허용하지 않은 포트는 바깥에서 막힌다 | 다른 컨테이너에서 `timeout 5 bash -c 'echo > /dev/tcp/172.17.0.2/9999'` | 통과 — 5초 타임아웃(종료 코드 124), 22번도 같은 결과 (4.5절) |
| 허용한 포트는 바깥에서 들어온다 | 같은 방식으로 20022·15034 | 통과 — 20022 연결 성공, 15034는 즉시 refused(리스너 없을 때) (4.5절) |

### 10.3 계정과 그룹 — 요구사항 3

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 역할 계정 3개가 있다 | `id agent-admin`, `id agent-dev`, `id agent-test` | 통과 — uid 1003·1004·1005 (5.1절) |
| 공용 그룹에 세 계정이 모두 속한다 | `getent group agent-common agent-core` | 통과 — `agent-common:x:1004:agent-admin,agent-dev,agent-test` (5.1절) |
| **`agent-admin`이 핵심 그룹에 속한다** | `id agent-admin` | 통과 — `groups=...,1004(agent-common),1005(agent-core)` (5.1절) |
| 핵심 그룹은 관리자·개발자 둘뿐이다 | `getent group agent-core` | 통과 — `agent-core:x:1005:agent-admin,agent-dev` (`agent-test` 없음) (5.1절) |
| sudoers 규칙을 별도 파일로 뒀고 권한이 맞다 | `ls -l /etc/sudoers.d/agent-admin` | 통과 — `-r--r----- 1 root root` (0440) (5.2절) |
| sudoers 문법 검사를 통과했다 | `sudo visudo -cf /etc/sudoers.d/agent-admin`, `sudo visudo -cf /etc/sudoers` | 통과 — 둘 다 `parsed OK` (5.2절) |
| 허용한 명령만 암호 없이 실행된다 | `sudo -u agent-admin sudo -n ufw status` | 통과 — 상태 출력됨 (5.3절) |
| 허용 범위 밖은 거부된다 | `sudo -u agent-admin sudo -n ufw status verbose`, `... ufw disable` | 통과 — 둘 다 `sudo: a password is required` (5.3절) |

### 10.4 디렉토리 권한과 접근 제어 목록 — 요구사항 4

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 기준 디렉토리와 하위 디렉토리 3개를 만들었다 | `ls -ld /home/agent-admin $AH`, `ls -ld $AH/upload_files $AH/api_keys /var/log/agent-app` | 통과 — 네 디렉토리 모두 존재 (6.1절) |
| 공용 자료 디렉토리를 공용 그룹에 열었다 | `ls -ld $AH/upload_files` | 통과 — `drwxrws---+ agent-admin agent-common` (6.1절) |
| **공용 자료 디렉토리 접근이 허용된다** | `sudo -u agent-dev ls -l $AH/upload_files`, `sudo -u agent-dev touch $AH/upload_files/dev-note.txt` | 통과 — 목록 조회·파일 생성 모두 성공 (6.5절) |
| **키 파일 디렉토리가 핵심 그룹으로 제한됐다** | `sudo ls -ld $AH/api_keys` | 통과 — `drwxrws--- agent-admin agent-core` (6.1·6.3절) |
| **로그 디렉토리가 핵심 그룹으로 제한됐다** | `ls -ld /var/log/agent-app` | 통과 — `drwxrws--- agent-admin agent-core` (6.1·6.3절) |
| **핵심 그룹 밖 계정이 키 파일 디렉토리에서 거부된다** | `sudo -u agent-test ls -l $AH/api_keys` | 통과 — `Permission denied` (6.5절) |
| **핵심 그룹 밖 계정이 로그 디렉토리에서 거부된다** | `sudo -u agent-test ls -l /var/log/agent-app` | 통과 — `Permission denied` (6.5절) |
| 핵심 그룹 계정은 로그 디렉토리에 쓸 수 있다 | `sudo -u agent-dev touch /var/log/agent-app/dev.log` | 통과 — 생성됨, 그룹이 `agent-core`로 상속 (6.5절) |
| **공용 자료 디렉토리에 계정별 접근 제어 목록을 걸었다** | `sudo setfacl -m u:agent-test:r-x $AH/upload_files`, `sudo setfacl -m d:u:agent-test:r-x $AH/upload_files` | 통과 — 설정 명령과 이후 `getfacl` 출력 둘 다 수록 (6.4절) |
| 접근 제어 목록이 실제로 적용됐다 | `sudo getfacl $AH/upload_files` | 통과 — `user:agent-test:r-x`와 `default:user:agent-test:r-x` (6.4절) |
| 접근 제어 목록이 걸린 것이 목록에 표시된다 | `sudo ls -ld $AH/upload_files` | 통과 — 권한 문자열 끝에 `+` (6.4절) |
| 테스터는 읽기만 되고 쓰기는 막힌다 | `sudo -u agent-test ls -l $AH/upload_files`, `sudo -u agent-test touch $AH/upload_files/test-note.txt` | 통과 — 조회는 성공, 생성은 `Permission denied` (6.5절) |
| 기본 항목이 새로 만든 파일에 상속된다 | `sudo getfacl --omit-header $AH/upload_files/dev-note.txt` | 통과 — `user:agent-test:r-x #effective:r--`가 자동으로 붙음 (6.5절) |

### 10.5 환경 변수와 키 파일 — 요구사항 5

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 환경 변수 4종이 로그인 셸에서 읽힌다 | `sudo -u agent-admin bash -lc 'env \| grep ^AGENT_'` | 통과 — `AGENT_HOME`·`AGENT_PORT`·`AGENT_UPLOAD_DIR`·`AGENT_KEY_PATH` (7.2절) |
| 대화형 셸에서도 읽힌다 | `sudo -u agent-admin bash -ic 'env \| grep ^AGENT_'` | 통과 — 같은 4종 (7.2절) |
| 경로를 절대 경로로 고정했다 | `sudo -u agent-admin cat /home/agent-admin/.agent_env` | 통과 — 네 값 모두 `/`로 시작 (7.1절) |
| 포트를 환경 변수로 고정했다 | 같은 명령 | 통과 — `AGENT_PORT=15034`, 방화벽에 연 포트와 같은 값 (7.1·4.3절) |
| 키 파일 권한이 핵심 그룹까지로 좁혀졌다 | `sudo ls -l $AH/api_keys/secret.key` | 통과 — `-rw-r----- agent-admin agent-core` (7.3절) |
| 핵심 그룹 밖 계정은 키 파일을 못 읽는다 | `sudo -u agent-test cat $AH/api_keys/secret.key` | 통과 — `Permission denied` (7.4절) |
| 핵심 그룹 계정은 읽을 수 있다 | `sudo -u agent-dev wc -c $AH/api_keys/secret.key`, `sudo -u agent-admin test -r ...` | 통과 — 크기 출력, 읽기 가능 (7.4절) |
| 키 값이 기록에 남지 않았다 | 키 파일 내용을 표준 입력으로 넘긴 `git grep -I -F -f -`로 커밋 히스토리 전체 검색 | 통과 — 0건. 입력도 `read -rs`로 받아 화면과 세션 로그에 안 남음 (7.3·9.3절) |

### 10.6 애플리케이션 실행 점검 — 요구사항 6 (완료 조건 ①)

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 아키텍처에 맞는 실행 파일을 골랐다 | `uname -m` | 통과 — `aarch64` → `agent-app-linux-arm64` (8.1절) |
| 실행 파일을 `$AGENT_HOME` 바로 아래 뒀다 | `sudo ls -l /home/agent-admin/agent-app/agent-app-linux-arm64` | 통과 — `-rwxr-x--- agent-admin agent-common` (8.1절) |
| **일반 계정으로 실행했다** | `sudo -u agent-admin -i` 후 `whoami`, 앱의 `[1/5]` | 통과 — `agent-admin`, `running as service user 'agent-admin' (uid=1003)` (8.2절) |
| 환경 변수 4종을 넘겨 실행했다 | `printenv \| grep ^AGENT_` 후 `./agent-app-linux-arm64 &` | 통과 — 4종 확인 후 실행, 앱의 `[2/5] [OK]` (8.2절) |
| **점검 5단계를 모두 통과했다** | 같은 화면 | 통과 — `[1/5]`~`[5/5]` 전부 `[OK]`, `All Boot Checks Passed!` (8.2절) |
| **마지막에 `Agent READY`가 출력된다** | 같은 화면 | 통과 — `Agent READY` (8.2절) |
| **지정 포트가 리슨 상태다** | `ss -tln \| grep -E "State\|15034"` | 통과 — `LISTEN 0 1 0.0.0.0:15034` (8.3절) |
| **프로세스가 둘(본 프로세스와 작업 프로세스)로 보인다** | `ps -u agent-admin -o pid,ppid,stat,cmd` | 통과 — pid 5158(본), 5159(자식, `SN`) 두 줄. 나머지 두 줄은 로그인 셸과 `ps` 자신 (8.3절) |
| 점검이 멈추면 어느 요구사항인지 드러난다 | 포트 점유 상태에서 재실행 / root로 실행 | 통과 — `[4/5] [FAIL] Port 15034 is already in use.` / `[1/5] [FAIL] Running as 'root' is forbidden.` (8.4절) |

### 10.7 문서 요건 — 요구사항 7

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 작업 순서를 실제 수행 차례대로 적었다 | 이 문서 1절 | 통과 — 9행 표, 각 행에 그 순서인 이유 포함 |
| 되돌리기 절차를 설정 변경 전에 적어 뒀다 | 이 문서 2절 | 통과 — 비상 접근 수단 + 11행 되돌리기 표 + SSH 포트 되돌리기 6단계 |
| 항목마다 확인 명령어를 함께 적었다 | 이 문서 3~8절, 그리고 이 표 | 통과 — 모든 확인 출력이 명령 프롬프트와 함께 수록 |
| 방화벽 도구를 선택한 이유를 직접 작성했다 | 이 문서 9.1절 | 통과 |
| 경로를 절대 경로로 적은 이유를 직접 작성했다 | 이 문서 9.2절 | 통과 |
| 키 값을 기록에서 제외한 이유를 직접 작성했다 | 이 문서 9.3절 | 통과 |
| 명령과 출력을 스크린샷이 아닌 텍스트로 실었다 | 저장소에 이미지 파일 0개 | 통과 — `docs/`와 루트에 `.png`·`.jpg` 없음 |
| 키·암호·키 파일을 저장소에 넣지 않았다 | 커밋 히스토리 전체를 키 값·암호 문자열로 검색 | 통과 — 0건, `secret.key` 파일 자체도 저장소에 없음 |
| 보너스 과제를 수행했다 | `docs/bonus.md` | 통과 — 방화벽 규칙 2개와 접근 제어 목록 항목을 되돌렸다 재적용, 비교 표 수록 |

### 10.8 전체 결과

위 표의 항목 **61개 전부 통과**다. 미션이 완료 조건으로 지목한 두 가지 중 ①은 10.6절
(점검 5단계 통과 + `Agent READY` + `0.0.0.0:15034` 리슨)에서, ②는 이 표 전체가 통과인
것으로 확인했다.
