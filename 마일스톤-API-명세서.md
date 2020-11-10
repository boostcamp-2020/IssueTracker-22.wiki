## 마일스톤 목록 조회

| URL         | Method | Auth required |
| ----------- | ------ | ------------- |
| `/milestones`|  `GET` |     NO      |


### Success Response

**Code** : `200 OK`

**Content** :
```json
 "milestones": [
      {
        "id": 1,
        "title": "week1",
        "description": "week1 milestone",
        "due_date": "2020-11-10T00:00:00.000Z",
        "open_issues": "1",
        "closed_issues": "0",
        "progress": "0.0000"
      }
]
```

<br>

## 마일스톤 생성

| URL         | Method | Auth required |
| ----------- | ------ | ------------- |
| `/milestones`|  `POST` |     NO      |

**Request Body** :
```json
{
        "title" : "test", 
	"description": "test",
	"due_date": "2020-12-25"
}
```

### Success Response

**Code** : `200 OK`

**Content** :
```json
  {
    "id": 1
  }
```