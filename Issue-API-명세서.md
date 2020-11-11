<br>

## 이슈 생성

| URL         | Method | Auth required |
| ----------- | ------ | ------------- |
| `/issues`|  `POST` |    YES      |

**Request Body** :
```
{
	"title" : "test", 
	"description": "test",
	"assignees": [],
	"labels": [],
	"milestone_id": 1  // optional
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