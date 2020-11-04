### [jest](https://jestjs.io/docs/en/getting-started)

- javascript testing framework
- Babel, TypeScript, Node, React, Angular, Vue 등을 사용한 프로젝트와 함께 동작
- 테스트 파일 감지하여 한꺼번에 실행 (기본 설정:  _ _ test _ _ 폴더 내의 js 파일 또는 .test.js / .spec.js 파일 감지)
- 비동기 코드를 검증할 때 jest는 테스트가 언제 끝나는지 알아야 하므로

### [supertest](https://github.com/visionmedia/supertest)

- http 테스팅을 위한 모듈

```jsx
// 예시
const request = require('supertest');
const express = require('express');

const app = express();

app.get('/user', function(req, res) {
  res.status(200).json({ name: 'john' });
});

request(app)
  .get('/user')
  .expect('Content-Type', /json/)
  .expect('Content-Length', '15')
  .expect(200)
  .end(function(err, res) {
    if (err) throw err;
  });
```

- request() : 슈퍼 테스트의 인터페이스는 노드의 http.Server 객체나 함수를 인자로 받는 형태이다. 인자로 받은 서버 객체가 요청 대기 상태가 아니라면 슈퍼 테스트는 임시로 포트를 열어 서버를 요청 대기 상태로 전환해 준다.
- expect(): 응답 검증

### 🔗 참고

[https://github.com/visionmedia/supertest](https://github.com/visionmedia/supertest)

[https://jeonghwan-kim.github.io/dev/2020/05/25/supertest.html](https://jeonghwan-kim.github.io/dev/2020/05/25/supertest.html)

[https://velog.io/@modolee/supertest-user-guide-01](https://velog.io/@modolee/supertest-user-guide-01)

[https://github.com/visionmedia/supertest](https://github.com/visionmedia/supertest)