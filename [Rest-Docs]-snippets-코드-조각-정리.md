# snippets 코드 조각 정리

Rest Docs를 사용하면서 문서들이 기능별로 디렉토리로 나누고, 기능 내에서도 성공 여부에 따라 문서 조각들로 나누고 싶었다.  
간단하게 사용 할 수 있으면서 generated-snippets의 하위 폴더를 깔끔하게 만들 수 있는 장점이 있었다.  

- documentation 메서드의 indentifier 인자 조정하기

기존에는 indentifier
```java
...
.andDo(documentation("login_success"
...
```
혹은
```java
...
.andDo(documentation("login_failed_로그인_실패_이유"
...
```
이러한 방식으로 indentifier을 지정했더니 문서 조각 파일이 너무 많이 생기는 문제가 발생했다.  
이를 기능별, 성공 여부 별로 구분하여 문서 조각들을 관리하기 위해서 indentifier의 내용을 일부 수정했다.

```java
...
.andDo(documentation("기능/성공/성공"
...
```
```java
...
.andDo(documentation("기능/실패/실패사유1"
...
```
이런 방식으로 바꿨을 때 문서 조각들이 훨씬 구조화 되도록 생성할 수 있었다.  
<img width="312" alt="스크린샷 2021-05-28 오후 2 38 35" src="https://user-images.githubusercontent.com/42570260/119935485-8a502180-bfc2-11eb-88ed-9404ca33d400.png">