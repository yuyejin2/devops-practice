## 문제

The system admins team of xFusionCorp Industries has set up some scripts on jump host that run on regular intervals and perform operations on all app servers in Stratos Datacenter. To make these scripts work properly we need to make sure the thor user on jump host has password-less SSH access to all app servers through their respective sudo users (i.e tony for app server 1). Based on the requirements, perform the following:

Set up a password-less authentication from user thor on jump host to all app servers through their respective sudo users.

xFusionCorp Industries의 시스템 관리자 팀은 jump host에 스크립트 몇 개를 만들어 두었습니다. 이 스크립트들은 정해진 주기마다 실행되면서 Stratos Datacenter의 모든 앱 서버에서 작업을 수행합니다.

스크립트가 제대로 동작하려면 jump host의 thor 사용자가 모든 앱 서버에 비밀번호 없이 SSH로 접속할 수 있어야 합니다. 이때 각 앱 서버에는 그 서버의 sudo 사용자로 접속합니다(예: 앱 서버 1은 tony).

작업 요구사항

1. 비밀번호 없는 SSH 인증 설정
* jump host의 thor 사용자가 모든 앱 서버의 각 sudo 사용자로 비밀번호 없이 접속할 수 있도록 설정합니다.

## 풀이

모든 작업은 jump host의 thor 계정에서 수행한다. 앱 서버에 따로 접속해서 작업할 필요는 없다.

| 서버 | 호스트 | 계정 |
|------|--------|------|
| App Server 1 | stapp01 | tony |
| App Server 2 | stapp02 | steve |
| App Server 3 | stapp03 | banner |

계정 정보는 실습 화면의 "Details of all Users and Servers"에서 확인할 수 있다.

① SSH 키 쌍 생성

```bash
ssh-keygen -t rsa
```

* ssh-keygen: SSH 키 쌍(공개키/개인키)을 만드는 명령어
* -t rsa: 키 종류를 RSA로 지정

질문이 세 번 나오는데 모두 Enter만 누른다.

* 저장 위치: 기본값 ~/.ssh/id_rsa
* passphrase(키 비밀번호): 비워 둔다. 값을 넣으면 접속할 때마다 그 비밀번호를 물어보기 때문에 비밀번호 없는 접속이 되지 않는다.

생성 확인:

```bash
ls ~/.ssh
```

결과:

```bash
id_rsa  id_rsa.pub
```

* id_rsa: 개인키 (jump host에만 보관)
* id_rsa.pub: 공개키 (앱 서버에 등록할 키)

② 공개키를 각 앱 서버에 복사

```bash
ssh-copy-id tony@stapp01
ssh-copy-id steve@stapp02
ssh-copy-id banner@stapp03
```

* ssh-copy-id: 내 공개키(id_rsa.pub)를 상대 서버 사용자의 ~/.ssh/authorized_keys에 추가한다. 폴더 생성과 권한 설정도 자동으로 해 준다.
* 처음 접속하는 서버이므로 `Are you sure you want to continue connecting (yes/no)?`가 나오면 yes를 입력한다.
* 서버마다 해당 사용자의 비밀번호를 한 번씩 입력한다. 이것이 비밀번호를 입력하는 마지막이다.

③ 비밀번호 없이 접속되는지 확인

```bash
ssh tony@stapp01
exit
ssh steve@stapp02
exit
ssh banner@stapp03
exit
```

비밀번호를 묻지 않고 바로 접속되면 성공이다. 세 서버 모두 확인한 뒤 Check를 누른다.

주의할 점

* 반드시 thor 계정에서 실행해야 한다. sudo나 sudo -i로 실행하면 root의 키가 만들어지므로 채점에서 실패한다.
* 앱 서버 쪽 사용자는 각 서버의 sudo 사용자(tony, steve, banner)여야 한다.

## 추가로 알게 된 내용

비밀번호 없는 SSH 접속의 원리

키 쌍(공개키/개인키)으로 인증한다.

* 접속하는 쪽이 키 쌍을 만든다. 개인키는 그대로 보관하고, 공개키를 서버 사용자의 ~/.ssh/authorized_keys에 등록한다.
* 접속할 때 서버가 등록된 공개키와 접속하는 쪽의 개인키를 맞춰 보고, 짝이 맞으면 비밀번호 없이 들여보낸다.
* 로그인에 쓰는 것은 개인키이고, 공개키는 서버에 등록해 두는 용도다. 공개키만 가지고는 접속할 수 없다.

키 파일 구분 방법

| 파일 내용 시작 부분 | 정체 |
|------|------|
| `ssh-rsa AAAA...`, `ssh-ed25519 AAAA...` (한 줄) | 공개키 |
| `-----BEGIN RSA PRIVATE KEY-----`, `-----BEGIN OPENSSH PRIVATE KEY-----` | 개인키 |
| `PuTTY-User-Key-File-...` (확장자 .ppk) | PuTTY용 개인키 |

접속 정보로 키 파일 + 아이피, 포트, 유저명, 패스워드를 받는 경우

AWS EC2의 .pem 파일처럼 "키 파일"로 전달받는 것은 대부분 개인키다. 관리자가 키 쌍을 만들어 공개키를 서버에 등록해 두고, 개인키를 사용자에게 나눠 준 것이다. 즉 이번 실습의 ①, ②단계를 관리자가 대신 해 주고 결과물만 넘겨준 상황이다.

| 단계 | 이번 실습 | 개인키를 받은 경우 |
|------|------|------|
| ① 키 쌍 생성 (ssh-keygen) | 내가 함 | 관리자가 함 |
| ② 공개키 서버 등록 (ssh-copy-id) | 내가 함 | 관리자가 미리 해 둠 |
| ③ 접속 | `ssh tony@stapp01` | `ssh -i 키파일 -p 포트 유저명@아이피` |
| 개인키 위치 | 만든 곳에서 밖으로 나가지 않음 | 관리자가 사용자에게 전달 |

개인키를 받아서 쓸 때 주의할 점

* 키 위치 지정: 기본 위치(~/.ssh/id_rsa)가 아니므로 -i로 지정하거나 ~/.ssh/config에 등록한다.

```bash
Host myserver
    HostName 1.2.3.4
    Port 2222
    User user
    IdentityFile ~/keys/server.pem
```

등록하면 `ssh myserver`만으로 접속할 수 있다.

* 파일 권한: 권한이 너무 열려 있으면 `UNPROTECTED PRIVATE KEY FILE!` 오류로 키 사용이 거부된다.

```bash
chmod 600 ~/keys/server.pem
```

600은 소유자만 읽고 쓸 수 있다는 뜻이다.

* 키 관리: 개인키는 신분증과 같아서 파일을 가진 사람은 누구든 접속할 수 있다. 공유하거나 메일·메신저에 남겨 두면 안 된다. 관리자도 같은 키의 사본을 가지고 있을 수 있고, 잃어버리면 관리자에게 새로 받아야 한다.
* 함께 받은 패스워드: 개인키 passphrase, 로그인 후 sudo 비밀번호, 또는 서버가 키와 비밀번호를 둘 다 요구하는 경우의 로그인 비밀번호 중 하나다.

보안 면에서는 이번 실습처럼 사용자가 직접 키를 만들고 개인키를 밖으로 내보내지 않는 방식이 원칙에 가깝다. 다만 사용자가 많거나 클라우드 서버를 처음 만들 때는 관리자가 키를 나눠 주는 방식도 흔히 쓴다.

관리자 입장: 새 유저를 만들고 개인키로 바로 접속하게 하는 방법

관리자가 새 유저를 만들고, 키 쌍을 만들어 공개키는 서버에 등록하고, 개인키는 사용자에게 전달하는 과정이다. 위에서 말한 "개인키를 전달받는 경우"가 이렇게 만들어진다. (예시 유저: devuser)

① 서버에 새 유저 생성 (서버, 관리자 권한)

```bash
sudo useradd -m devuser
sudo passwd devuser
```

* useradd -m: 유저를 만들면서 홈 디렉터리(/home/devuser)도 함께 만든다. -m이 없으면 홈 디렉터리가 생기지 않을 수 있어 키를 둘 곳(~/.ssh)이 없다.
* passwd: 비밀번호 설정. 키로만 접속시킨다면 생략해도 되지만 sudo를 쓰게 하려면 필요하다. 접속 정보와 함께 받는 패스워드가 보통 이것이다.

② 키 쌍 생성 (관리자 PC나 서버 어디서든)

```bash
ssh-keygen -t rsa -b 4096 -f devuser_key -C "devuser"
```

* -b 4096: 키 길이를 4096비트로 지정 (기본값보다 강함)
* -f devuser_key: 기본 위치(~/.ssh/id_rsa) 대신 지정한 이름으로 저장. 관리자 자신의 키를 덮어쓰지 않으려면 꼭 지정한다.
* -C "devuser": 공개키 끝에 붙는 메모(주석). authorized_keys에서 누구의 키인지 알아보기 쉽다.
* 결과: devuser_key(개인키), devuser_key.pub(공개키)

③ 공개키를 새 유저의 authorized_keys에 등록 (서버)

```bash
sudo mkdir -p /home/devuser/.ssh
sudo sh -c 'cat devuser_key.pub >> /home/devuser/.ssh/authorized_keys'
sudo chown -R devuser:devuser /home/devuser/.ssh
sudo chmod 700 /home/devuser/.ssh
sudo chmod 600 /home/devuser/.ssh/authorized_keys
```

* mkdir -p: .ssh 폴더 생성. 이미 있으면 그냥 넘어간다.
* cat ... `>>`: 공개키를 authorized_keys 끝에 덧붙인다. `>`를 쓰면 기존 키가 지워진다. sudo cat ... `>>` 파일이라고 쓰면 `>>` 부분이 관리자 권한 없이 실행되어 실패하므로 sudo sh -c '...'로 감싼다.
* chown -R devuser:devuser: 소유자를 devuser로 변경. 관리자가 만들어 root 소유로 남아 있으면 키 인증이 거부된다.
* chmod 700 / 600: 본인만 접근할 수 있도록 권한을 좁힌다.

권한이 가장 많이 실수하는 부분이다. .ssh 폴더나 authorized_keys가 다른 사람도 쓸 수 있게 열려 있거나 소유자가 다르면 SSH가 키를 무시한다. 이때 오류 없이 비밀번호만 물어보기 때문에 원인을 찾기 어렵다.

ssh-copy-id를 쓰면 ③을 자동으로 해 주지만, devuser의 비밀번호로 한 번 접속할 수 있어야 한다. 관리자가 직접 넣을 때는 위처럼 수동으로 하는 경우가 많다.

④ 개인키를 사용자에게 전달

devuser_key 파일을 안전한 방법으로 전달한다. 메일이나 메신저에 그대로 붙여 넣는 것은 피하고, 전달 후에는 관리자 쪽에 남은 사본을 지우는 것이 원칙이다.

⑤ 사용자가 개인키로 접속

```bash
chmod 600 devuser_key
ssh -i devuser_key devuser@서버아이피
```

포트가 22번이 아니면 -p 포트를 붙인다.

접속이 안 될 때 확인할 것

* 서버 설정: /etc/ssh/sshd_config에서 PubkeyAuthentication yes인지 확인한다. 설정을 바꿨다면 sudo systemctl restart sshd로 재시작한다.
* 권한과 소유자: ls -la /home/devuser/.ssh로 소유자가 devuser인지, 권한이 700/600인지 확인한다. 홈 디렉터리(/home/devuser) 자체가 다른 사람도 쓸 수 있게 열려 있어도 거부된다.
* SELinux: SELinux가 켜진 서버에서는 폴더를 수동으로 만들면 보안 레이블이 맞지 않아 거부될 수 있다. sudo restorecon -Rv /home/devuser/.ssh로 레이블을 바로잡는다.
* 원인 보기: ssh -v -i devuser_key devuser@서버아이피처럼 -v를 붙이면 어느 단계에서 실패하는지 자세히 나온다. 서버에서는 /var/log/secure(RHEL 계열)나 /var/log/auth.log(Ubuntu)에서 원인을 확인할 수 있다.

더 안전한 방법은 사용자가 자기 PC에서 키를 만들고 공개키만 관리자에게 보내는 것이다. 그러면 관리자는 ③만 하면 되고, 개인키는 만든 사람 밖으로 나가지 않는다. 이번 실습의 방식에 더 가깝다.

## 정리

이번 문제에서 중요한 것은 키를 thor 계정으로 만들고, 공개키를 각 서버의 sudo 사용자에게 등록하는 것이다.

```bash
ssh-keygen -t rsa # 키 쌍 생성
ls ~/.ssh # 생성 확인
ssh-copy-id 유저명@서버 # 공개키를 서버에 등록
ssh 유저명@서버 # 비밀번호 없이 접속되는지 확인
ssh -i 키파일 -p 포트 유저명@아이피 # 전달받은 개인키로 접속
chmod 600 키파일 # 개인키 권한 설정
sudo useradd -m 유저명 # 홈 디렉터리와 함께 유저 생성
ssh-keygen -t rsa -b 4096 -f 키이름 -C "메모" # 이름을 지정해 키 쌍 생성
chown -R 유저:유저 ~/.ssh # .ssh 소유자 변경
chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys # .ssh 권한 설정
```

배운 점: SSH 키 인증은 "개인키는 내가, 공개키는 서버가" 가지는 구조이며, 키를 직접 만들든 전달받든 서버에 공개키가 등록되어 있고 내가 짝이 맞는 개인키를 가지고 있으면 비밀번호 없이 접속할 수 있다.
