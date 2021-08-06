### 사용 DBMS
MySQL

### 회원 테이블
users : 회원 관리를 위한 테이블
| 이름 | 데이터 타입 | 제약 | 설명 |
|---|-----|---|------|
|id|INT UNSIGNED|pk, unique, not null, auto increment|회원 고유 번호|
|username|VARCHAR(20)|not null, unique|회원 ID|
|password|VARCHAR(255)|not null|회원 비밀번호|
|e-mail|VARCHAR(50)|not null, unique|회원 e-mail|
### 메인화면 글 테이블
main : 메인화면 게시글 테이블
| 이름 | 데이터 타입 | 제약 | 설명 |
|---|-----|---|------|
|username|VARCHAR(20)|pk, unique, not null|글 작성자 ID|
|title|VARCHAR(100)|not null|글 제목|
|text|MEDIUMTEXT|not null|글 내용|
|image|MEDIUMTEXT||이미지 이름|
|createdAt|DATETIME|not null|생성시각|
### 게시판 테이블
posts : 게시판 CRUD 및 검색을 위한 테이블
| 이름 | 데이터 타입 | 제약 | 설명 |
|---|-----|---|------|
|id|INT UNSIGNED|pk, unique, not null, auto increment|글 고유 번호|
|title|VARCHAR(100)|not null|글 제목|
|text|MEDIUMTEXT|not null|글 내용|
|image|MEDIUMTEXT||이미지 이름|
|createdAt|DATETIME|not null|생성시각|
|username|foreign key|not null|글 작성자 ID|