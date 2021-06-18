`2021-06-18(금)`

# 1. DTO 안에는 List만 넣자.

# 2. Domain 안에는 일급 컬렉션!
```text

- 가능한 DTO는 1급 컬렉션없어야 함.
- 루트 DTO의 1급 컬렉션은 필요하다. 
  - JSON을 표현하기 위함임.

- DTO는 객체가 아니다.

```



`2021-06-15(화)`

# 1. domain 과 repository 는 dto 를 import 해서는 안된다.

```text
Controller: HTTP 요청을 Service에 전달해서, Service가 반환한 값을 HTTP 응답으로 반환

Service: 컨트롤러에서 전달해준 RequsetDTO를 Repository에 Domain 객체로 변환해서 전달 후, 
Repostirory가 반환한 Domain 객체를 다시 ResonponseDTO로 가공해서  Controller에 전달
------------------------------------------------------ (✂ 분리) ----------------------------------------------------------------------------
Repository: DB 데이터를 가져와서 Domain 객체 생성
```


# 2. 생성자 안에는 로직이 들어가서는 안된다. 
 - 생성자를 최대한 단순하게 설계하라는 것.
 - 로직이 들어가는 순간 SRP(단일 책임 원칙)에 위반되기 때문에, 역할과 책임을 분리해야 한다.
 - https://steady-coding.tistory.com/396


# 3. 일급 컬렉션을 사용한다.
 - 비즈니스에 종속적인 자료구조
 - 불변성 보장
 - 상태와 행위를 합칠 수 있음
 - 이름 있는 컬렉션
 - https://jojoldu.tistory.com/412