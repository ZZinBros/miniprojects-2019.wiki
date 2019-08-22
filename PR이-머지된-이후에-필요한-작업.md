feat -> dev로 PR을 보내고 수락되었습니다. 무엇을 해야 할까요?

1. feat 브랜치를 보관합니다. 우리는 태그 방법을 씁니다.
```
// 현재 feat 브랜치에 있음
git tag -a [*태그이름] -m [태그메세지]
git push [zzinbros_레포] [*태그이름]
```
태그이름의 prefix는 `archive`로 합니다.

2. 작업 브랜치를 동기화합니다.
dev의 상태로 feat을 동기화합니다.
```
// 현재 feat 브랜치에 있음
git fetch [리모트 레포] dev
git reset --hard fetch_head
```

3. 친구할까요?
