# gaebaeksiu가 만든 것들

바이브코딩으로 만든 홈페이지를 모아둔 링크 페이지: https://hys7628.github.io/

## 새 홈페이지 추가하기

1. `projects.json`에 항목을 하나 더 적는다. 순서는 상관없다 (`date`가 최신인 것이 위로 온다).

```json
{
  "title": "이름",
  "description": "한 줄 설명",
  "date": "2027-01",
  "url": "https://…",
  "image": "images/파일이름.jpg",
  "button": "홈페이지 열기"
}
```

2. 썸네일은 16:9(960×540) 이미지로 `images/`에 넣는다. 없으면 `image` 줄을 지운다.
3. `main`에 push하면 1~2분 뒤 반영된다.
