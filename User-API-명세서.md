## GitHub OAuth 로그인 요청

| URL         | Method | Auth required |
| ----------- | ------ | ------------- |
| `/users/github-login`|  `GET` |     NO      |


<br>

## GitHub OAuth 콜백

| URL         | Method | Auth required |
| ----------- | ------ | ------------- |
| `/users/github-login/callback`|  `GET` |     NO      |

<br>

## 유저 목록 조회

| URL         | Method | Auth required |
| ----------- | ------ | ------------- |
| `/users`|  `GET` |     YES      |


### Success Response

**Code** : `200 OK`

**Content** :
```json
"users": [
      {
        "id": 1,
        "nickname": "bk",
        "profile_url": "https://user-images.githubusercontent.com/39620410/98635843-00fc3900-2369-11eb-948c-89c417820af9.png"
      }
]
```
<br>

## 로그인된 유저 조회

| URL         | Method | Auth required |
| ----------- | ------ | ------------- |
| `/users/me`|  `GET` |      YES      |


### Success Response

**Code** : `200 OK`

**Content** :
```json
 "user": {
      "id": 3,
      "email": "chiy323@gmail.com",
      "nickname": "YimJiYoung",
      "profile_url": "https://avatars2.githubusercontent.com/u/37496919?v=4"
    }
```