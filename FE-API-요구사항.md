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


# IssueList 조회

IssueList page에 보여 줄 리스트

`GET /api/issue?issueList=''`

## Request Header

```json
Autorization: "Bearer ${jwt}"
```


## Response

```json
{ issueList: [{id: 1, title: 'title', content: 'content', ... }, {id: 2, title: 'title', content: 'content', ... }, ...] }
```

# Issue 작성

사용자가 이슈를 작성하고, 완료 버튼을 눌렀을 때

`POST /api/issue?issueAdd=''`

## Request Body

```json
{ title: "title", content: "content", attachFile: '' }
```