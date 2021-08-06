## 회원 가입
```
POST /auth/signup
```
**Request Data**
```
{
    "username": string,
    "password": string,
    "name": sring,
    "email": string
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
    "token": string
    "username": string
}
```

***

## post: 게시글 스키마
```
{
    "id": int,          // 글 고유 번호, 메인 화면 게시글 = 1
    "title": string,    // 글 제목
    "text": string,     // 글 내용
    "image": string,    // 이미지 이름
    "createdAt": Date,  // 생성 시각
    "username": string  // 글 작성자 ID
}
```
## 게시글 목록
```
GET /posts?username=:username/:year/:month
```
**Request Data**

없음

**Response Data**
```
{
    {
        "id": int,
        "image": string,
        "createdAt": Date,
        "username": string
    },
    ...
}
```
## 메인화면 & 게시글 가져오기
```
메인화면: GET /main?username=:username/:id
게시글: GET /posts?username=:username/:id
```
**Request Data**

없음

**Response Data**
```
{
    post
}
```
## 새 게시글 생성
```
POST /posts?username=:username
```
**Request Data**
```
{
    "title": string,
    "text": string,
    "image": string
}
```
**Response Data**
```
{
    post
}
```
## 메인화면 & 게시글 수정
```
메인화면: PUT /main?username=:username/1
게시글: PUT /posts?username=:username/:id
```
**Request Data**
```
{
    "title": string,
    "text": string,
    "image": string
}
```
**Response Data**
```
{
    post
}
```
## 게시글 삭제
```
DELETE /posts?username=:username/:id
```
**Request Data**

없음

**Response Data**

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
    "token": string,
    "username": string,
    "email": string
}
```