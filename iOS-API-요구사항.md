백엔드에게 필요한 API 를 요청하기 위해, 요구사항을 정리하는 문서

자신이 어떤 HTTP 요청으로, 어떤 응답을 받고 싶은지 적어주시면 노을이 그대로 만들어 드립니다!

조회(GET), 추가(POST), 수정(PUT), 삭제(DELETE)


# GET /api/ios/issues


```json
{
  "issues": [
    {
      "issue_id": 2,
      "milestone": {
        "id": 1,
        "title": "마일스톤 제목1",
        "description": "마일스톤 내용",
        "due_date": "2021-06-17T14:41:18.324"
      },
      "title": "열린 이슈 타이틀1",
      "content": "열린 이슈 설명1",
      "status": true,
      "writer": {
        "email": "neo@test.com",
        "name": "네오",
        "avatar_url": "http://testProfile.image.url"
      },
      "created_date_time": "2021-06-17T14:41:18.326",
      "assignees": {
        "users": [
          {
            "email": "noel@test.com",
            "name": "노을",
            "avatar_url": "http://testProfile.image.url"
          },
          {
            "email": "pyro@test.com",
            "name": "파이로",
            "avatar_url": "http://testProfile.image.url"
          }
        ]
      },
      "labels": {
        "labels": [
          {
            "id": 1,
            "title": "라벨 타이틀4",
            "description": "라벨 설명1",
            "background_color_hexa": "#FF0000",
            "text_color_hexa": "#000000"
          },
          {
            "id": 2,
            "title": "라벨 타이틀5",
            "description": "라벨 설명2",
            "background_color_hexa": "#FF0000",
            "text_color_hexa": "#000000"
          },
          {
            "id": 3,
            "title": "라벨 타이틀6",
            "description": "라벨 설명3",
            "background_color_hexa": "#FF0000",
            "text_color_hexa": "#000000"
          }
        ]
      }
    },
    {
      "issue_id": 3,
      "milestone": {
        "id": 2,
        "title": "마일스톤 제목2",
        "description": "마일스톤 내용",
        "due_date": "2021-06-17T14:41:18.325"
      },
      "title": "열린 이슈 타이틀2",
      "content": "열린 이슈 설명2",
      "status": true,
      "writer": {
        "email": "neo@test.com",
        "name": "네오",
        "avatar_url": "http://testProfile.image.url"
      },
      "created_date_time": "2021-06-17T14:41:18.326",
      "assignees": {
        "users": [
          {
            "email": "noel@test.com",
            "name": "노을",
            "avatar_url": "http://testProfile.image.url"
          },
          {
            "email": "pyro@test.com",
            "name": "파이로",
            "avatar_url": "http://testProfile.image.url"
          }
        ]
      },
      "labels": {
        "labels": [
          {
            "id": 1,
            "title": "라벨 타이틀4",
            "description": "라벨 설명1",
            "background_color_hexa": "#FF0000",
            "text_color_hexa": "#000000"
          },
          {
            "id": 2,
            "title": "라벨 타이틀5",
            "description": "라벨 설명2",
            "background_color_hexa": "#FF0000",
            "text_color_hexa": "#000000"
          },
          {
            "id": 3,
            "title": "라벨 타이틀6",
            "description": "라벨 설명3",
            "background_color_hexa": "#FF0000",
            "text_color_hexa": "#000000"
          }
        ]
      }
    },
    {
      "issue_id": 4,
      "milestone": {
        "id": 3,
        "title": "마일스톤 제목3",
        "description": "마일스톤 내용",
        "due_date": "2021-06-17T14:41:18.325"
      },
      "title": "열린 이슈 타이틀3",
      "content": "열린 이슈 설명3",
      "status": true,
      "writer": {
        "email": "neo@test.com",
        "name": "네오",
        "avatar_url": "http://testProfile.image.url"
      },
      "created_date_time": "2021-06-17T14:41:18.326",
      "assignees": {
        "users": [
          {
            "email": "noel@test.com",
            "name": "노을",
            "avatar_url": "http://testProfile.image.url"
          },
          {
            "email": "pyro@test.com",
            "name": "파이로",
            "avatar_url": "http://testProfile.image.url"
          }
        ]
      },
      "labels": {
        "labels": [
          {
            "id": 1,
            "title": "라벨 타이틀4",
            "description": "라벨 설명1",
            "background_color_hexa": "#FF0000",
            "text_color_hexa": "#000000"
          },
          {
            "id": 2,
            "title": "라벨 타이틀5",
            "description": "라벨 설명2",
            "background_color_hexa": "#FF0000",
            "text_color_hexa": "#000000"
          },
          {
            "id": 3,
            "title": "라벨 타이틀6",
            "description": "라벨 설명3",
            "background_color_hexa": "#FF0000",
            "text_color_hexa": "#000000"
          }
        ]
      }
    }
  ]
}

```