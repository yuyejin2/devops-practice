# 별지: Ansible은 주로 어떻게 사용하나

[Install Ansible.md](./Install%20Ansible.md)의 추가 정리.

Ansible은 여러 서버에 같은 작업을 한 번에, 같은 결과로 하고 싶을 때 쓴다. 지금까지 서버 3대에 하나씩 접속해서 반복한 일(006의 cron 등록 같은 작업)을 컨트롤러에서 명령 한 번으로 끝내는 도구다.

## 기본 구성 세 가지

### 1. 인벤토리: 관리할 서버 목록

```ini
[app_servers]
stapp01 ansible_user=tony
stapp02 ansible_user=steve
stapp03 ansible_user=banner
```

서버를 그룹으로 묶어 두면 그룹 이름으로 한꺼번에 작업할 수 있다.

### 2. 애드혹(ad-hoc) 명령: 한 줄짜리 즉석 작업

```bash
ansible app_servers -i inventory -m ping
ansible app_servers -i inventory -m yum -a "name=cronie state=present" --become
```

* -m: 사용할 모듈 (ping, yum, service 등)
* -a: 모듈에 넘길 인자
* --become: sudo 권한으로 실행

간단한 상태 확인이나 일회성 작업에 쓴다.

### 3. 플레이북: 작업 순서를 적어 둔 YAML 파일

006 문제(cron 설치 및 등록)를 플레이북으로 쓰면 다음과 같다.

```yaml
- name: cron 설정
  hosts: app_servers
  become: yes
  tasks:
    - name: cronie 설치
      yum:
        name: cronie
        state: present

    - name: crond 시작 및 자동 시작 등록
      service:
        name: crond
        state: started
        enabled: yes

    - name: root에 cron 작업 추가
      cron:
        name: "hello test"
        minute: "*/5"
        job: "echo hello > /tmp/cron_text"
        user: root
```

```bash
ansible-playbook -i inventory cron.yml
```

서버 3대에 접속해서 하나씩 하던 일이 명령 한 번으로 끝난다. 실무에서는 주로 이 방식을 쓴다.

## 핵심 특징: 멱등성(idempotency)

플레이북에는 "무엇을 할지"가 아니라 "어떤 상태여야 하는지"를 적는다.

* `state: present`: 설치되어 있어야 함
* `state: started`: 실행 중이어야 함

Ansible은 현재 상태를 확인하고 다를 때만 바꾼다. 그래서 같은 플레이북을 여러 번 실행해도 결과가 같다. 이를 멱등성이라고 한다.

셸 스크립트로 `echo ... >> authorized_keys`를 두 번 실행하면 같은 줄이 두 번 들어가지만, Ansible 모듈은 이미 있으면 아무것도 하지 않는다.

## 실무에서 많이 쓰는 경우

| 용도 | 예시 |
|------|------|
| 서버 초기 설정 | 새 서버에 기본 패키지, 사용자, 방화벽, 시간 동기화 일괄 적용 |
| 설정 통일 | Nginx·DB 설정 파일을 템플릿(Jinja2)으로 만들어 서버마다 값만 바꿔 배포 |
| 애플리케이션 배포 | 코드 복사 → 서비스 재시작을 여러 서버에 순서대로 |
| 보안 패치 | 전체 서버에 패키지 업데이트 |
| 계정과 SSH 키 관리 | 신입사원 공개키를 모든 서버에 등록, 퇴사자 키 일괄 삭제 |

마지막 항목은 007 별지에서 정리한 "③ 공개키만 보내는 방식"을 서버가 많을 때 자동화하는 방법이다. authorized_key 모듈에 공개키를 넣으면 서버 수십 대에 한 번에 등록되고, chown과 chmod도 모듈이 알아서 맞춰 준다.

## 다른 도구와의 위치

| 도구 | 역할 |
|------|------|
| Terraform | 서버나 네트워크 같은 인프라를 만든다 (100 Days of DevOps Day 94~) |
| Ansible | 만들어진 서버 안을 설정한다 |

실무에서는 "Terraform으로 서버 생성 → Ansible로 서버 설정" 순서로 함께 쓰는 경우가 많다.

100 Days of DevOps에서는 Day 82~93에서 인벤토리, 플레이북, 모듈(copy, file, yum, service, lineinfile, blockinfile), 템플릿, 조건문을 하나씩 다룬다.

## 정리

```bash
ansible 그룹 -i 인벤토리 -m 모듈 -a "인자" # 애드혹 명령
ansible 그룹 -i 인벤토리 -m ping # 접속 확인
ansible-playbook -i 인벤토리 플레이북.yml # 플레이북 실행
```

배운 점: Ansible은 인벤토리(대상), 모듈(작업 단위), 플레이북(작업 순서)으로 구성되며, 원하는 상태를 선언하는 방식이라 여러 번 실행해도 결과가 같다. 서버마다 접속해서 반복하던 작업을 한 곳에서 일관되게 처리할 수 있다.
