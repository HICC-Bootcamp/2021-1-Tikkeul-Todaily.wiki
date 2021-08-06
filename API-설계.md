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
## 메인 화면
```
GET /main?username=:username
```
**Request Data**

없음

**Response Data**

```
{
    "id": int,
    "title": string,
    "text": string,
    "image": string,
    "createdAt": Date,
    "username": string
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
## 게시글 보기
```
GET /posts?username=:username/:id
```
**Request Data**

없음

**Response Data**
```
{
    "id": int,
    "title": string,
    "text": string,
    "image": string,
    "createdAt": Date,
    "username": string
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
    "id": int,
    "title": string,
    "text": string,
    "image": string,
    "createdAt": Date,
    "username": string
}
```
## 게시글 수정
```
POST /posts?username=:username/:id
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
    "id": int,
    "title": string,
    "text": string,
    "image": string,
    "createdAt": Date,
    "username": string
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
## 설정 화면
```
POST /settings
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