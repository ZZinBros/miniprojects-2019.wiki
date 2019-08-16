보통 EC2 인스턴스를 새로 생성하면 서버에 적용되어있는 Localtime이 우리나라 시간과 다릅니다. Localtime이 현지 시간과 다르면 로그가 찍힐 때 시간이 다르게 찍혀서 보기에 상당히 불편하므로, Localtime을 변경해두는 것이 좋습니다. shell을 통한 변경 방법은 아래와 같습니다.<br>

### time정보 확인
```
timedatactl
```

### 변경 가능한 time존 확인
```
timedatectl list-timezones
```

### localtime 변경
```
sudo timedatectl set-timezone Asia/Seoul
```
<br>
참고 reference : https://linuxize.com/post/how-to-set-or-change-timezone-on-ubuntu-18-04/