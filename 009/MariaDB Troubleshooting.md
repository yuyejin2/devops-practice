## 문제

There is a critical issue going on with the Nautilus application in Stratos DC. The production support team identified that the application is unable to connect to the database. After digging into the issue, the team found that mariadb service is down on the database server.

Look into the issue and fix the same.

Stratos DC의 Nautilus 애플리케이션에 심각한 문제가 발생했습니다. 운영 지원 팀이 확인해 보니 애플리케이션이 데이터베이스에 연결하지 못하고 있습니다.

원인을 자세히 살펴본 결과, 데이터베이스 서버에서 mariadb 서비스가 멈춰 있는 것을 발견했습니다.

작업 요구사항

1. 장애 원인 파악 및 해결
* 데이터베이스 서버에서 mariadb 서비스가 멈춘 원인을 찾아 해결합니다.

이번 문제는 "서비스를 시작하라"가 아니라 "원인을 찾아 해결하라"이므로, 서비스를 바로 시작하기보다 왜 멈췄는지부터 확인해야 한다.

## 풀이

장애 대응 순서: 상태 확인 → 시작 시도 → 로그로 원인 찾기 → 원인 확인 → 해결 → 재발 방지 → 검증

① DB 서버 접속

```bash
ssh peter@stdb01
```

DB 서버의 호스트와 계정은 실습 화면의 "Details of all Users and Servers"에서 확인할 수 있다.

② 상태 확인 및 시작 시도

```bash
sudo systemctl status mariadb
sudo systemctl start mariadb
```

시작에 실패했다. 단순히 멈춰 있던 것이 아니라 시작을 막는 원인이 있다는 뜻이다.

③ 로그로 원인 찾기

```bash
sudo journalctl -xeu mariadb
```

* journalctl: systemd가 남긴 서비스 로그를 본다.
* -u mariadb: mariadb 서비스 로그만 본다.
* -x: 오류에 대한 설명을 덧붙여 보여 준다.
* -e: 로그의 맨 끝(최근)으로 바로 이동한다.

핵심 로그:

```bash
mariadb-prepare-db-dir: Database MariaDB is not initialized, but the directory /var/lib/mysql is not empty...
mariadb-prepare-db-dir: Make sure the /var/lib/mysql is empty before running mariadb-prepare-db-dir.
systemd[1]: mariadb.service: Control process exited, code=exited, status=1
systemd[1]: Failed to start MariaDB 10.5 database server.
```

* MariaDB가 시작되기 전에 mariadb-prepare-db-dir 스크립트(ExecStartPre)가 먼저 실행되어 데이터 디렉터리(/var/lib/mysql)를 점검한다.
* 이 점검이 실패(exit status 1)해서 MariaDB 시작 자체가 실패했다.

로그 오른쪽이 잘려서 안 보일 때는 다음처럼 보면 끝까지 보인다.

```bash
sudo journalctl -u mariadb --no-pager | tail -n 20
```

④ 데이터 디렉터리 확인

```bash
sudo ls -ld /var/lib/mysql
```

결과:

```bash
ls: cannot access '/var/lib/mysql': No such file or directory
```

데이터 디렉터리 자체가 없다. 권한 문제가 아니라 폴더가 사라진 상황이다.

⑤ 데이터를 살릴 수 있는지 확인

폴더를 바로 새로 만들면 DB가 빈 상태로 시작된다. 그 전에 폴더가 다른 이름으로 옮겨졌는지, 설정상 위치가 바뀌었는지 확인한다.

```bash
sudo ls -l /var/lib | grep -i mysql
```

결과:

```bash
drwxr-xr-x 1 mysql mysql 4096 Apr 29 2026 mysqld
```

```bash
ls -ltr /var/lib/mysqld
```

결과:

```bash
total 0
```

* /var/lib에는 mysqld 폴더 하나뿐이고, 안은 비어 있다. 옮겨진 데이터는 없다.

```bash
sudo grep -r datadir /etc/my.cnf /etc/my.cnf.d/
```

결과:

```bash
/etc/my.cnf.d/mariadb-server.cnf:datadir=/var/lib/mysql
```

* grep -r: 지정한 파일과 폴더 안을 모두 뒤져서 datadir이 들어간 줄을 찾는다.
* 설정상 데이터 디렉터리는 /var/lib/mysql이다.

정리: MariaDB는 /var/lib/mysql을 찾는데 그 폴더가 없고, 다른 이름으로 옮겨진 데이터도 없다.

⑥ 데이터 디렉터리 생성 및 서비스 시작

```bash
sudo mkdir /var/lib/mysql
sudo chown mysql:mysql /var/lib/mysql
sudo chmod 755 /var/lib/mysql
sudo systemctl start mariadb
```

* mkdir: 설정 파일이 가리키는 데이터 디렉터리를 만든다.
* chown mysql:mysql: MariaDB는 mysql 사용자로 실행되므로 이 사용자가 폴더에 쓸 수 있어야 한다. sudo로 만들면 소유자가 root가 되므로 꼭 바꿔야 한다.
* start: 빈 폴더이므로 mariadb-prepare-db-dir가 이번에는 "비어 있으니 새로 초기화"로 판단해 기본 DB를 자동으로 만든 뒤 서비스를 띄운다.

mysqld 폴더는 비어 있지만 원래 용도를 모르므로 그대로 둔다.

⑦ 재발 방지 (부팅 시 자동 시작)

```bash
sudo systemctl is-enabled mariadb
sudo systemctl enable mariadb
```

| 명령 | 하는 일 | 재부팅하면 |
|------|------|------|
| `systemctl start` | 지금 서비스를 실행 | 꺼진 상태로 돌아감 |
| `systemctl enable` | 부팅할 때 자동으로 실행되도록 등록 | 자동으로 다시 켜짐 |

is-enabled 결과가 enabled면 이미 등록된 것이고, disabled면 enable로 등록한다. 장애를 해결할 때는 "지금 살리기(start)"와 "다시 안 나게 하기(enable)"를 함께 하는 것이 기본이다.

⑧ 검증

```bash
sudo systemctl status mariadb
sudo ls -l /var/lib/mysql
```

* active (running)이면 성공이다.
* /var/lib/mysql 안에 mysql, performance_schema 같은 폴더가 새로 생겼으면 초기화까지 정상적으로 된 것이다.

모두 확인한 뒤 Check를 누른다.

## 추가로 알게 된 내용

로그의 안내 문구를 그대로 따르면 안 되는 경우

로그에 "/var/lib/mysql을 비우라(Make sure ... is empty)"는 문구가 있지만, 데이터 디렉터리가 있는 상황이었다면 절대 지우면 안 된다. 그 안에 DB 데이터가 들어 있어서, 실제 운영 장애였다면 데이터를 모두 날리는 조치가 된다. 로그 문구보다 "왜 초기화가 안 된 것으로 보이는지"를 먼저 확인해야 한다.

같은 로그가 나오는 다른 원인: 디렉터리 소유자·권한 문제

mariadb-prepare-db-dir는 mysql 사용자로 실행된다. /var/lib/mysql이 있어도 소유자가 root로 바뀌어 있으면 mysql 사용자가 폴더 안을 들여다볼 수 없어서, 시스템 DB 폴더(mysql)가 실제로는 있는데도 없다고 판단한다. 이때는 같은 로그가 나오며 다음으로 해결한다.

```bash
sudo chown -R mysql:mysql /var/lib/mysql
sudo systemctl start mariadb
```

007에서 .ssh 소유자가 틀리면 키가 무시되던 것과 같은 종류의 문제다. 서비스는 정해진 사용자로 실행되므로, 그 사용자가 접근해야 하는 파일과 폴더의 소유자·권한이 맞아야 한다.

MariaDB가 시작되지 않을 때 흔한 원인

| 로그에 보이는 말 | 원인 | 확인·해결 |
|------|------|------|
| No such file or directory (/var/lib/mysql) | 데이터 디렉터리 없음 | 옮겨진 폴더 확인 → 없으면 생성 후 chown |
| Permission denied | 데이터 디렉터리 소유자·권한 문제 | `ls -ld` 확인 → `chown -R mysql:mysql` |
| .pid, .sock 파일을 만들 수 없음 | /run/mariadb 없음 또는 권한 문제 | `mkdir -p /run/mariadb` → `chown mysql:mysql` |
| No space left on device | 디스크 가득 참 | `df -h` → 불필요한 파일 정리 |
| unknown variable, 설정 파일 줄 번호 | 설정 파일 오류 | /etc/my.cnf, /etc/my.cnf.d/ 해당 줄 수정 |

실제 운영이었다면

이번 상황은 데이터 디렉터리가 사라진 사고다. 새 폴더로 서비스는 살아나지만 DB는 비어 있으므로, 백업에서 데이터를 복구하는 작업이 이어져야 한다. 또 폴더가 왜 사라졌는지(누가, 언제, 어떤 작업으로)도 확인해 재발을 막아야 한다.

## 정리

이번 문제에서 중요한 것은 바로 서비스를 시작하는 것이 아니라 로그로 원인을 찾고, 데이터를 살릴 수 있는지 확인한 뒤 해결하는 것이다.

```bash
sudo systemctl status 서비스 # 상태 확인
sudo journalctl -xeu 서비스 # 서비스 로그 확인
sudo journalctl -u 서비스 --no-pager | tail -n 20 # 잘린 로그 끝까지 보기
sudo ls -ld 디렉터리 # 디렉터리 존재·소유자·권한 확인
sudo grep -r datadir /etc/my.cnf /etc/my.cnf.d/ # 데이터 디렉터리 설정 확인
sudo chown mysql:mysql 디렉터리 # 서비스 실행 사용자로 소유자 변경
sudo systemctl is-enabled 서비스 # 자동 시작 등록 여부 확인
sudo systemctl enable 서비스 # 부팅 시 자동 시작 등록
```

배운 점: 장애 대응은 상태 확인 → 로그 → 원인 확인 → 해결 → 재발 방지 → 검증 순서로 한다. 로그의 안내 문구를 그대로 따르기보다 실제 상태를 먼저 확인해야 하며, 특히 데이터를 지우거나 새로 만드는 조치 전에는 기존 데이터를 살릴 수 있는지부터 확인해야 한다.
