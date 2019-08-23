## 사용 용도

1. Controller 계층에서 결과, 제어 흐름을 테스트할 때 씀
2. 실제 JPA가 어떻게 동작하는지 테스트 해볼려면 @DataJPaTest로 RepositoryTest를 하거나 Service 테스트에서 @Autowired로 직접 테스트하는 게 좋음
3. 아래 방법이 절대 정답은 아닙니다. 다양한 방법이 존재하니 찾아보는 것을 권합니다.

## 초기 세팅
```
@AutoConfigureMockMvc
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.MOCK)
class FriendControllerTest {
```

초기 어노테이션은 위처럼 주고 씀.

```
    MockMvc mockMvc;

    @MockBean
    UserService userService;

    @MockBean
    FriendService friendService;

    @Autowired
    FriendController friendController;
```

컨트롤러 클래스 안의 서비스 계층위에 @MockBean을 Controller에는 @Autowired를 씀


```
        mockMvc = MockMvcBuilders.standaloneSetup(friendController)      // 위에서 선언한 컨트롤러
                .setControllerAdvice(new UserControllerExceptionAdvice())
                .setCustomArgumentResolvers(new UserArgumentResolver())  // ArgumentResolver나 Advice도 설정가능 
                .alwaysDo(print())
                .build();
```

위와 같이 설정. (저는 주로 Before함수에서 설정함) 

## 주로 쓰는 함수

1. given()
```       
given(userService.register(userRequestDto))
                .willReturn(user);
```
입력과 출력을 테스트 코드에서 미리 정의해줄 수 있음. 
컨트롤러 내에서는 ```register()```가 ```userRequestDto```와 같은 입력을 받으면 ```user```를 결과값으로 내줌

2. verify()
```
 verify(userService, times(1)).delete(BASE_ID, loginUserDto);
```

컨트롤러가 함수를 제대로 호출하는지 확인할 수 있음.
userService.delete()```가 컨트롤러 내에서 한번 호출되는지 확인하는 함수.  
첫번째 매개변수에 확인하고 싶은 객체, 두번째에 times()로 횟수를 지정함. 

3. 
```
        mockMvc.perform(put("/users/" + BASE_ID)                     //메소드, URL 지정
                .contentType(MediaType.APPLICATION_FORM_URLENCODED)  //Form 입력일 때
                .sessionAttr(UserSession.LOGIN_USER, loginUserDto)   //session 값을 집어넣을 수 있음
                .param("name", userUpdateDto.getName())              //form 입력일 때 param()을 써야함 
                .param("email", userUpdateDto.getEmail()))
                .andExpect(status().is3xxRedirection());             //상태코드 확인
```

4. 
```
        mockMvc.perform(post("/friends")
                .contentType(MediaType.APPLICATION_JSON_UTF8)
                .content(new ObjectMapper().writeValueAsString(friendRequestDto)) //@RequestBody로 전달할때
                .sessionAttr(UserSession.LOGIN_USER, loginUserDto))
                .andExpect(status().isFound());
```

## 주의할 점

1. MockMvc 테스트를 할 때 설정해주는 입력, 출력 객체는 반드시 ```equals()```를 제대로 정의해야 함.    
2. 로그인이 필요할 때는 반드시 Resolver를 설정해줘야 함

## 참고 사이트

- Entity 클래스 id null일 때 테스트 방법
https://medium.com/@geminikim/%EA%B0%9C%EC%9D%B8%EC%B7%A8%ED%96%A5-jpa-%EC%82%AC%EC%9A%A9%EA%B8%B0-2%ED%8E%B8-entity-with-getter-setter-and-test-a0305af69090



