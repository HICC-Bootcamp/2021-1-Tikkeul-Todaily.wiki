## 회원 가입
```
POST /auth/signup
```
**Request Data**
```
{
    "username": string,  // 회원 ID
    "password": string,  // 회원 비밀번호
    "email": string      // 회원 e-mail
}
```
**Response Data**
```
{
    "token": string,
    "username": string
}
```
## 로그인
```
POST /auth/login
```
**Request Data**
```
{
    "username": string,
    "password": string
}
```
**Response Data**
```
{
    "token": string,
    "username": string
}
```

***
**`content` 스키마**
```
{
    "id": int,          // 글 고유 번호, 메인 화면 게시글 = 1
    "title": string,    // 글 제목
    "text": string,     // 글 내용
    "image": string,    // 이미지 이름
    "created_at": Date, // 생성 시각
    "username": string  // 글 작성자 ID, Foreign key
}
```
## 게시글 목록
```
GET /board?username=:username/:year/:month
```
**Request Data**

없음

**Response Data `200`**
```
{
    [content, content ....]
}
```
## 메인화면 & 게시글 가져오기
```
메인화면: GET /main?username=:username/:id
게시글: GET /board?username=:username/:id
```
**Request Data**

없음

**Response Data `200`**
```
{
    content
}
```
## 새 게시글 생성
```
POST /board?username=:username
```
**Request Data**
```
{
    "title": string,
    "text": string,
    "image": string
}
```
**Response Data `201`**
```
{
    content
}
```
## 메인화면 & 게시글 수정
```
메인화면: PUT /main?username=:username/1
게시글: PUT /board?username=:username/:id
```
**Request Data**
```
{
    "title": string,
    "text": string,
    "image": string
}
```
**Response Data `200`**
```
{
    content
}
```
## 게시글 삭제
```
DELETE /board?username=:username/:id
```
**Request Data**

없음

**Response Data `204`**

없음

***

## 설정 화면
```
GET /settings
```
**Request Data**

없음

**Response Data**
```
{
    "username": string,
    "email": string
}
```