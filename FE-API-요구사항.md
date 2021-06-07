백엔드에게 필요한 API 를 요청하기 위해, 요구사항을 정리하는 문서

자신이 어떤 HTTP 요청으로, 어떤 응답을 받고 싶은지 적어주시면 노을이 그대로 만들어 드립니다!

조회(GET), 추가(POST), 수정(PUT), 삭제(DELETE)

# 로그인 API

GitHub Authorization Code 를 클라이언트 서버에 전달해서, jwt 를 받아오는 API 를 원합니다!

`POST /api/auth?code=""`

## Request Body

```txt
{ code: "string" }
```

## Response

```txt
{ token: "jwt_token" }
```
