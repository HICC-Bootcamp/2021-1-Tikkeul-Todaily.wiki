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
**Response `201`**

없음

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
**Response `200`**
```
{
    "username": string,
    "access_token": string
}
```
***
## `content`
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
## 메인 화면 글 가져오기
```
메인화면: GET /main/:username
```
**Request Data**

없음

**Response `200`**
```
{
    content
}
```
## 메인화면 수정
```
메인화면: PUT /main/:username
```
**Request Data**
```
{
    "title": string,
    "text": string,
    "image": string
}
```
**Response `200`**
```
{
    content
}
```
## 게시글 목록 가져오기
```
GET /posts/:username
```
**Request Data**

없음

**Response Data `200`**
```
{
    [content, content ....]
}
```
## 게시글 가져오기
```
GET /posts/:username/:id
id = 글 고유번호
```
**Request Data**

없음

**Response `200`**
```
{
    content
}
```
## 새 게시글 생성
```
POST /posts
```
**Request Data**
```
{
    "title": string,
    "text": string,
    "image": string
}
```
**Response `201`**
```
{
    content
}
```
## 게시글 수정
```
PUT /posts/:username/:id
```
**Request Data**
```
{
    "title": string,
    "text": string,
    "image": string
}
```
**Response `200`**
```
{
    content
}
```
## 게시글 삭제
```
DELETE /posts/:username/:id
```
**Request Data**

없음

**Response `204`**

없음

***

## 설정 화면
```
GET /settings
```
**Request Data**

없음

**Response Data `200`**
```
{
    "username": string,
    "email": string
}
```