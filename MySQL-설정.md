## 개요
현재 서버에서는 MySQL 5.7을 사용하고 있다.

## 설치
(서버에서는 대충 apt로 설치하면 된다는 내용)

## DB 생성
다음 명령을 MySQL 콘솔에서 실행한다.

```mysql
CREATE DATABASE `wootecobook` DEFAULT CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_unicode_ci';
```

## 접근용 계정 생성
다음 명령을 MySQL 콘솔에서 차례대로 실행한다. 이 명령은 `zzinbros`라는 MySQL 계정을 생성한 뒤 `wootecobook` DB에 대한 권한을 부여한다. 여기서 접근 패스워드는 `1234`이다.

```mysql
CREATE USER 'zzinbros'@'localhost' IDENTIFIED BY '1234';
GRANT ALL PRIVILEGES ON `wootecobook `.* TO 'zzinbros'@'localhost';
FLUSH PRIVILEGES;
```

참고:
 * https://blog.lael.be/post/917
 * https://dev.mysql.com/doc/refman/5.7/en/grant.html

## DB 삭제
개발중인 서버 애플리케이션에서 DB 구조가 바뀌었을 때, 기존 DB 구조가 문제가 될 가능성이 있다. 그럴 때는 다음 링크를 참조하여 DB를 삭제해야 할 수도 있다. 하지만 이는 최후의 수단이므로 반드시 신중하여야 한다.

https://dev.mysql.com/doc/refman/5.7/en/drop-database.html