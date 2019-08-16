### install
- open jdk 설치
```
sudo apt update
sudo apt install openjdk-8-jdk
```

- jenkins 설치
```
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
```
젠킨스를 AWS instance에 설치하면 8080 port에 젠킨스가 뜹니다. 8080 port로 접근하면 password를 입력하는 페이지가 나오고,
AWS instance 어디에 jenkins password가 저장되어있는지 알려줍니다. 복사해서 붙여넣기 하고 설치하면 끝!

### jenkins configure
execute shell에 아래 코드만 넣어줍니다
```
sudo sh /home/ubuntu/project_name/deploy.sh
```

### jenkins에 sudo 권한 주기
아래 명령어로 visudo 파일을 열어 sudo 권한 설정
```
sudo visudo
```
```
# User privileges specification
jenkins ALL=(ALL:ALL) NOPASSWD: ALL
```
설정 방법 참고 : http://labs.ssen.name/Server/Jenkins/Jenkins%EC%97%90%EC%84%9C%20sudo%20%EA%B6%8C%ED%95%9C%EC%9D%84%20%EC%8B%A4%ED%96%89%EC%8B%9C%ED%82%A4%EA%B8%B0.html

이렇게 설정해주고, deploy.sh를 작성해서 project directory 안에 넣어주면 끝!

### Webhook 관련 설정
하단 블로그 참고<br>
https://jojoldu.tistory.com/139 