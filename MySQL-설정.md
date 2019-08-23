## 개요
현재 서버에서는 MySQL 5.7을 사용하고 있다.

## 설치
(대충 우리 서버에서는 `apt`로 설치하면 된다는 내용)

설치가 끝난 뒤, MySQL 서버의 설정 파일인 `/etc/mysql/mysql.conf.d/mysqld.cnf`의 맨 밑에 아래의 3개 줄을 추가한다. 이 설정은 현재 우리가 사용하고 있는 MySQL 5.7 버전에서 유효하다.
```ini
character-set-server = utf8mb4
collation_server = utf8mb4_unicode_ci
skip-character-set-client-handshake
```

설정이 완료되었으면 다음 명령으로 MySQL 서버를 재시작한다.
```shell
sudo service mysql restart
```

참고:
 * https://blog.lael.be/post/917
 * https://www.lesstif.com/pages/viewpage.action?pageId=20775198

## DB 생성
다음 명령을 MySQL 콘솔에서 실행한다. 위에서 인코딩 관련 기본값을 이미 설정했기 때문에, 추가적인 옵션을 주지 않아도 이렇게 만든 데이터베이스에서 한글 저장에 문제가 없다.

```mysql
CREATE DATABASE `wootecobook`;
```

참고:
 * https://dev.mysql.com/doc/refman/5.7/en/create-database.html

## 접근용 계정 생성
다음 명령을 MySQL 콘솔에서 차례대로 실행한다. 이 명령은 `zzinbros`라는 MySQL 계정을 생성한 뒤 `wootecobook` DB에 대한 권한을 부여한다. 여기서 해당 계정의 접근 패스워드는 `1234`이다.

```mysql
CREATE USER 'zzinbros'@'localhost' IDENTIFIED BY '1234';
GRANT ALL PRIVILEGES ON `wootecobook `.* TO 'zzinbros'@'localhost';
FLUSH PRIVILEGES;
```

참고:
 * https://dev.mysql.com/doc/refman/5.7/en/create-user.html
 * https://dev.mysql.com/doc/refman/5.7/en/grant.html

## DB 삭제
개발중인 서버 애플리케이션에서 DB 구조가 바뀌었을 때, 기존 DB 구조가 문제가 될 가능성이 있다. 그럴 때는 다음 명령으로 DB를 삭제해야 할 수도 있다. 하지만 이는 최후의 수단이므로 반드시 신중하여야 한다.

```mysql
DROP DATABASE `wootecobook`;
```

참고:
 * https://dev.mysql.com/doc/refman/5.7/en/drop-database.html