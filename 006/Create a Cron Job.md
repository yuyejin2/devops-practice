## 문제

The Nautilus system admins team has prepared scripts to automate several day-to-day tasks. They want them to be deployed on all app servers in Stratos DC on a set schedule. Before that they need to test similar functionality with a sample cron job. Therefore, perform the steps below:

a. Install cronie package on all Nautilus app servers and start crond service.

b. Add a cron */5 * * * * echo hello > /tmp/cron_text for root user.

Nautilus 시스템 관리자 팀은 여러 일상 업무를 자동화하는 스크립트를 준비했습니다.

이 스크립트들을 Stratos DC의 모든 애플리케이션 서버에 배포하여 정해진 일정에 따라 실행되도록 하려고 합니다. 그 전에 샘플 cron 작업으로 같은 기능을 먼저 테스트해야 합니다.

작업 요구사항

1. cronie 패키지 설치 및 crond 서비스 시작
* 모든 Nautilus 애플리케이션 서버에 cronie 패키지를 설치합니다.
* crond 서비스를 시작합니다.
2. root 사용자에 cron 작업 추가
* root 사용자에게 `*/5 * * * * echo hello > /tmp/cron_text` cron 작업을 추가합니다.

## 풀이

앱 서버 3대(stapp01, stapp02, stapp03)에서 아래 과정을 똑같이 반복한다.

| 서버 | 호스트 | 계정 |
|------|--------|------|
| App Server 1 | stapp01 | tony |
| App Server 2 | stapp02 | steve |
| App Server 3 | stapp03 | banner |

계정 정보는 실습 화면의 "Details of all Users and Servers"에서 확인할 수 있다.

① 서버 접속

```bash
ssh tony@stapp01
```

* ssh: 원격 서버에 접속하는 명령어
* tony@stapp01: stapp01 서버에 tony 계정으로 접속

② cronie 패키지 설치

```bash
sudo yum install -y cronie
```

* sudo: 관리자(root) 권한으로 실행
* yum install: RHEL/CentOS 계열에서 패키지 설치
* -y: 설치 확인 질문에 자동 동의
* cronie: crond 데몬과 crontab 명령어를 제공하는 패키지

설치 확인:

```bash
rpm -q cronie
```

③ crond 서비스 시작

```bash
sudo systemctl enable --now crond
```

* systemctl: 서비스를 관리하는 명령어 (시작, 중지, 상태 확인 등)
* enable: 서버 재부팅 후에도 서비스가 자동으로 시작되도록 등록
* --now: 등록과 동시에 서비스를 바로 시작 (enable + start)

상태 확인:

```bash
sudo systemctl status crond
```

결과에 `Active: active (running)`이 보이면 정상이다. q를 누르면 빠져나온다.

④ root 사용자에 cron 작업 추가

```bash
sudo crontab -e
```

* crontab: 사용자별 cron 작업 목록을 관리하는 명령어
* -e: crontab을 편집기(vi)로 연다
* sudo를 붙였으므로 현재 계정이 아니라 root 사용자의 crontab이 열린다 (`sudo crontab -u root -e`와 같음)

vi 편집기에서 다음 순서로 입력한다.

1. i → 입력 모드
2. 아래 한 줄 입력 (기존 내용이 있으면 그 아래 새 줄에)
3. Esc → :wq → Enter (저장 후 종료)

```bash
*/5 * * * * echo hello > /tmp/cron_text
```

`crontab: installing new crontab` 메시지가 나오면 등록된 것이다.

⑤ 등록 확인

```bash
sudo crontab -l
```

crontab -l은 등록된 cron 작업 목록을 출력하는 명령어다.

결과:

```bash
*/5 * * * * echo hello > /tmp/cron_text
```

5분 정도 지난 뒤 실제 실행 여부도 확인할 수 있다.

```bash
cat /tmp/cron_text
```

결과:

```bash
hello
```

⑥ 다음 서버로 이동

```bash
exit
ssh steve@stapp02 # ②~⑤ 반복
ssh banner@stapp03 # ②~⑤ 반복
```

세 서버 모두 작업을 마친 뒤 Check를 누른다.

## 추가로 알게 된 내용

cron이란?

정해진 시간이나 주기에 맞춰 명령어나 스크립트를 자동으로 실행하는 Linux의 작업 스케줄러다. crond 서비스가 1분마다 crontab을 확인하고, 실행할 시간이 된 작업을 실행한다.

cron 표현식 구조

```bash
*/5   *   *   *   *    echo hello > /tmp/cron_text
 분   시   일   월  요일   실행할 명령
```

* `*/5`: 5분마다 (0, 5, 10, 15 … 분)
* `*`: 모든 값 (매시, 매일, 매월, 모든 요일)
* `>`: 파일 내용을 덮어쓰기 때문에 /tmp/cron_text에는 항상 hello 한 줄만 남는다 (`>>`는 이어 쓰기)

crontab 등록 방법 비교

```bash
sudo crontab -e
```

편집기로 열어 직접 한 줄을 추가한다. 기존 작업이 유지된다.

```bash
echo '*/5 * * * * echo hello > /tmp/cron_text' | sudo crontab -
```

한 줄로 등록할 수 있지만 root의 기존 crontab을 통째로 덮어쓴다. 기존 작업을 보존해야 하는 실제 운영 환경에서는 crontab -e로 추가하는 편이 안전하다.

## 정리

이번 문제에서 중요한 것은 모든 앱 서버에 같은 작업을 빠짐없이 적용하는 것과, cron 작업을 현재 계정이 아니라 root 사용자에게 등록하는 것이다.

```bash
sudo yum install -y cronie # cronie 설치
sudo systemctl enable --now crond # crond 시작 및 자동 시작 등록
sudo systemctl status crond # 서비스 상태 확인
sudo crontab -e # root의 crontab 편집
sudo crontab -l # root의 crontab 확인
```

배운 점: 작업 대상이 여러 서버일 때는 서버별로 설치 → 서비스 시작 → 설정 → 검증을 같은 순서로 반복해야 하고, crontab은 등록 방법에 따라 기존 작업이 덮어써질 수 있으므로 방식을 골라 써야 한다.
