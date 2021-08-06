### 사용 DBMS
MySQL

### 회원 테이블
users : 회원 관리를 위한 테이블
| 이름 | 데이터 타입 | 제약 | 설명 |
|---|-----|---|------|
|id|INT UNSIGNED|pk, auto increment|회원 고유 번호|
|username|VARCHAR(20)|not null, unique|회원 ID|
|password|VARCHAR(255)|not null|회원 비밀번호|
|email|VARCHAR(50)|not null, unique|회원 e-mail|
### 로그인 테이블
login : 로그인을 위한 테이블
| 이름 | 데이터 타입 | 제약 | 설명 |
|---|-----|---|------|
|username|VARCHAR(20)|pk|회원 ID|
|password|VARCHAR(255)|not null|회원 비밀번호|
### 게시글 테이블
board : 게시글 CRUD 및 검색을 위한 테이블
| 이름 | 데이터 타입 | 제약 | 설명 |
|---|-----|---|------|
|id|INT UNSIGNED|pk, auto increment|글 고유 번호|
|title|VARCHAR(100)|not null|글 제목|
|text|MEDIUMTEXT||글 내용|
|image|MEDIUMTEXT||이미지 이름|
|created_at|DATETIME|not null|생성 시각|
|username|ON DELETE CASCADE, ON UPDATE CASCADE|not null|글 작성자 ID, Foreign key|