## th:replace="TARGET_PATH"

`HTML`안에서 경로를 정할때는 "/"로 시작할 수 있습니다.
```html
<html>
   <link rel="stylesheet" href="/css/app.css">
   ...
   <script src="/js/foo.js"></script>
</html>
```

`tymeleaf`에서는 `/`가 들어가면 `templete resolving exception`이 발생합니다.

```html
<!-- 에러 발생 -->
<div th:replace="/path/to/file.html"></div> 

<!-- 정상 -->
<div th:replace="path/to/file.html"></div>
```
