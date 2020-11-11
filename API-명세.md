# [API 명세서](https://docs.google.com/spreadsheets/d/1-54HOP-ZShDqzAO8a4ERdTsgoik2rP5WnmpC334Wpq8/edit#gid=0)

- `/users` : [User API](https://github.com/boostcamp-2020/IssueTracker-22/wiki/User-API-%EB%AA%85%EC%84%B8%EC%84%9C)
- `/issues` : [Issue API](https://github.com/boostcamp-2020/IssueTracker-22/wiki/Issue-API-%EB%AA%85%EC%84%B8%EC%84%9C)
- `/milestones`: [Milestone API](https://github.com/boostcamp-2020/IssueTracker-22/wiki/%EB%A7%88%EC%9D%BC%EC%8A%A4%ED%86%A4-API-%EB%AA%85%EC%84%B8%EC%84%9C)
- `/labels`: [Label API](https://github.com/boostcamp-2020/IssueTracker-22/wiki/Label-API-%EB%AA%85%EC%84%B8%EC%84%9C)

## Response 
```
{
  "success": [true|false],
  "content": {
    // success true일 때 
  }
  "message": "" // success false일 때 
}
```