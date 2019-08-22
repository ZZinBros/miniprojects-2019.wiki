## 개요
현재 서버에서는 MySQL 5.7을 사용하고 있다.

## 설치
(서버에서는 대충 apt로 설치하면 된다는 내용)

## DB 생성
다음 명령을 MySQL 콘솔에서 차례대로 실행한다.

```mysql
CREATE DATABASE `wootecobook` DEFAULT CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_unicode_ci';
CREATE USER 'zzinbros'@'localhost' IDENTIFIED BY '1234';
GRANT ALL PRIVILEGES ON `wootecobook `.* TO 'zzinbros'@'localhost';
FLUSH PRIVILEGES;
```

참고:
 * https://blog.lael.be/post/917
 * https://dev.mysql.com/doc/refman/5.7/en/grant.html
