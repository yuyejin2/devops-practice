## 문제

During the weekly meeting, the Nautilus DevOps team discussed about the automation and configuration management solutions that they want to implement. While considering several options, the team has decided to go with Ansible for now due to its simple setup and minimal pre-requisites. The team wanted to start testing using Ansible, so they have decided to use jump host as an Ansible controller to test different kind of tasks on rest of the servers.

Install ansible version 4.9.0 on Jump host using pip3 only. Make sure Ansible binary is available globally on this system, i.e all users on this system are able to run Ansible commands.

Nautilus DevOps 팀은 주간 회의에서 도입하려는 자동화 및 구성 관리 솔루션을 논의했습니다. 여러 방안을 검토한 끝에, 설정이 간단하고 사전 요구사항이 적은 Ansible을 우선 사용하기로 했습니다.

팀은 Ansible 테스트를 시작하려고 하며, jump host를 Ansible 컨트롤러로 사용해 나머지 서버들을 대상으로 여러 작업을 테스트하기로 했습니다.

작업 요구사항

1. Ansible 설치
* jump host에 ansible 4.9.0 버전을 pip3로만 설치합니다.
2. 전역 사용 가능
* Ansible 실행 파일이 시스템 전체에서 사용 가능해야 합니다. 즉, 이 시스템의 모든 사용자가 Ansible 명령을 실행할 수 있어야 합니다.

## 풀이

모든 작업은 jump host의 thor 계정에서 수행한다. 핵심은 sudo를 붙여서 설치하는 것이다.

① pip3 확인

```bash
pip3 --version
```

버전이 나오면 다음 단계로 넘어간다. command not found가 나오면 먼저 설치한다.

```bash
sudo yum install -y python3-pip
```

* python3-pip: pip3 명령을 제공하는 패키지

② Ansible 4.9.0 설치

```bash
sudo pip3 install ansible==4.9.0
```

* pip3 install: Python 패키지를 설치한다.
* ansible==4.9.0: == 뒤에 버전을 적으면 그 버전을 정확히 설치한다. 버전을 적지 않으면 최신 버전이 설치되어 채점에서 실패한다.
* sudo: 이 문제의 핵심. 시스템 공용 위치에 설치되도록 한다.

| 설치 방법 | ansible 명령이 설치되는 위치 | 사용할 수 있는 사람 |
|------|------|------|
| `sudo pip3 install` | /usr/local/bin/ | 모든 사용자 |
| `pip3 install` (sudo 없이) | /home/thor/.local/bin/ | thor만 |

문제에서 모든 사용자가 Ansible 명령을 실행할 수 있어야 한다고 했으므로 sudo를 붙인다. `pip3 install --user`도 thor에게만 설치되므로 쓰면 안 된다.

③ 설치 확인

```bash
which ansible
```

결과:

```bash
/usr/local/bin/ansible
```

which는 명령어 실행 파일의 위치를 알려 준다. /usr/local/bin이면 모든 사용자가 쓸 수 있는 위치다.

```bash
pip3 show ansible
```

결과에 `Version: 4.9.0`이 보이면 버전이 맞다.

```bash
ansible --version
```

여기서는 `ansible [core 2.11.x]`처럼 4.9.0이 아닌 다른 숫자가 나온다. 잘못 설치된 것이 아니다 (아래 "추가로 알게 된 내용" 참고).

④ 다른 사용자도 실행할 수 있는지 확인 (선택)

```bash
ls -l /usr/local/bin/ansible
```

권한이 -rwxr-xr-x처럼 마지막 자리에 x가 있으면 다른 사용자도 실행할 수 있다.

모두 확인한 뒤 Check를 누른다.

## 추가로 알게 된 내용

Ansible이란?

여러 서버의 설정과 작업을 자동화하는 구성 관리 도구다. 명령을 내리는 서버(컨트롤러)에서 플레이북을 실행하면, 대상 서버들에 SSH로 접속해 작업을 수행한다.

* 에이전트리스(agentless): 대상 서버에 별도 프로그램을 설치할 필요가 없다. SSH와 Python만 있으면 된다. 문제에서 말한 "간단한 설정, 최소한의 사전 요구사항"이 이것이다.
* 컨트롤러: 이번 문제에서는 jump host. Ansible은 컨트롤러에만 설치한다.
* Day 7(007)에서 thor가 앱 서버에 비밀번호 없이 SSH로 접속하도록 설정한 것이 바로 Ansible 같은 자동화 도구가 서버에 접속하기 위한 준비다.

ansible 버전과 ansible-core 버전

| 이름 | 의미 | 확인 방법 |
|------|------|------|
| ansible (4.9.0) | ansible-core에 여러 모듈 모음(collection)을 묶은 패키지 전체의 버전 | `pip3 show ansible` |
| ansible-core (2.11.x) | 실제 ansible 명령을 실행하는 엔진의 버전 | `ansible --version` |

ansible 4.x는 ansible-core 2.11을 기반으로 한다. 그래서 `ansible --version`에는 4.9.0이 아니라 core 버전이 표시된다. 설치한 패키지 버전은 `pip3 show ansible`로 확인하는 것이 정확하다.

pip로 설치하는 이유

* Ansible은 Python으로 만들어져 있어서 pip로 설치할 수 있다.
* yum(dnf)으로 설치하면 OS 저장소에 있는 버전만 설치할 수 있지만, pip로는 `==버전`으로 원하는 버전을 정확히 지정할 수 있다.

sudo pip 설치 시 주의할 점

* sudo pip3 install은 시스템 전체 Python 환경에 패키지를 설치한다. OS가 yum으로 설치한 Python 패키지와 충돌할 수 있어서, 실제 운영 환경에서는 가상환경(venv)이나 pipx를 쓰는 경우가 많다.
* 이번 문제처럼 "모든 사용자가 사용"이 조건일 때는 시스템 공용 위치에 설치해야 하므로 sudo로 설치한다.

## 정리

이번 문제에서 중요한 것은 버전을 정확히 지정하고, 모든 사용자가 쓸 수 있도록 sudo로 시스템 공용 위치에 설치하는 것이다.

```bash
pip3 --version # pip3 설치 여부 확인
sudo yum install -y python3-pip # pip3가 없을 때 설치
sudo pip3 install ansible==4.9.0 # 버전을 지정해 전역 설치
which ansible # 실행 파일 위치 확인 (/usr/local/bin)
pip3 show ansible # 설치된 패키지 버전 확인
ansible --version # ansible-core 버전 확인
```

배운 점: pip 설치는 sudo 여부에 따라 설치 위치와 사용할 수 있는 사람이 달라진다. 또 ansible 패키지 버전과 ansible-core 엔진 버전은 다르므로, 버전을 확인할 때는 무엇을 확인하는지 구분해야 한다.
