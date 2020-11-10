## 레이블 목록 조회

| URL         | Method | Auth required |
| ----------- | ------ | ------------- |
| `/labels`|  `GET` |     NO      |


### Success Response

**Code** : `200 OK`

**Content** :
```json
 "labels": [
      {
        "id": 1,
        "name": "feature",
        "description": "feature",
        "color_code": "#7dcda0"
      },
      {
        "id": 2,
        "name": "backend",
        "description": "backend",
        "color_code": "#111111"
      }
    ]
```