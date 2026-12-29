# ADT 및 도메인 설계

## 1. 설계 원칙
- 
## 2. 공통 ID와 상태 규칙
- 반드시 구조체 중 하나의 속성은 PK, 식별자여야 한다.
- 모든 속성은 NOT NULL 제약조건 기본으로 가지지만 예외가 있는 경우 따로 표시한다.
- 연결되는 관계 속에서 member 없는 post, post 없는 comment 등 존재할 수 없는 항목에 대해서 예외처리를 반드시 한다. (댓글[COMMENT] 달 경우에 원글[post]가 존재하는지 확인 후에 작성 가능 등등이 유지되어야 한다.

- 속성명 공통화
	- NM - name - 문자열 (이름)
	- ID - identification - 문자열 (아이디)
	- PWH - password HASH - 문자열 (비밀번호 해시)
	- STS - STATUS - A | W ( 각각 ACTIVE , WITHDRAWN 의미)
	- TTL - TITLE - 문자열(제목)
	- BDY - BODY - 문자열(내용)
	- RT - ROOT - 문자열(가장 최상위)
	- AT - CREATED AT - DATETIME (작성일 (년월일 시 분초 까지))


	도메인 공통화
	- CMT - COMMENT (댓글)
	- MEM - MEMBER (회원)
	- PST - POST (게시글)
	- RCT - REACT (반응)
	- RCTD - REACT_DETAIL (반응 상세)
## 3. Member 설계

- MEM_ID : int , PK - 회원 아이디
- MEM_NM : 문자열, NOT NULL, UNIQUE - 회원명(닉네임)
- MEM_LOGIN_ID : 문자열, NOT NULL - 로그인 아이디
- MEM_PWH : 문자열, NOT NULL -  회원 비밀번호 해시
- MEM_STS : CHAR, A | W - 회원 상태

제약 조건
- 회원명 한글 2자, 영문 2자 이상
- 회원명 중복 불가
- 회원 아이디 - PK
- 로그인 아이디 - 영문 + 숫자만 가능, 5자 이상~ 20자 이하
- 회원 비밀번호 - 영문 소문자 + 숫자 + 특수문자 조합 4자 이상 20자 이하
- 탈퇴회원은 로그인 불가 (MEMBER_STS = W 인 회원)
## 4. Post 설계

- PST_ID : INT, PK - 글 id
- PST_TITLE : 문자열 - 글 제목
- PST_STORY : 문자열 - 글 내용
- PST_STS : CHAR, A | W - 글 상태
- PST_AT : DATETIME - 게시글 작성 시각
- MEM_ID : INT, FK -> MEMBER.MEM_ID 

제약 조건
- 글 제목 5자 이상 20자 이하
- 글 내용 1자 이상 100자 이하 
- 회원 아이디가 NULL 이거나 존재하지 않을 경우 post 작성 불가
## 5. Comment 설계
- CMT_ID : INT, PK - 댓글 ID
- CMT_BDY: 문자열, NOT NULL - 댓글 내용
- CMT_STS: CHAR, A | W - 댓글 상태
- CMT_RT_ID : INT, default =0 - 부모 댓글 ID
- CMT_AT : DATETIME - 댓글 작성 시각
- PST_ID :  int, FK → POST.PST_ID
- MEM_ID :  int, FK → Member.member_id

제약조건
- COMMENT_ID - c로 시작한다. 
- 댓글 작성 가능에 대한 대상으로는 제약이 없다. 모두 작성 가능하다.
- 글 작성자는 비롯한 모든 member는 본인의 댓글을 제외한 모든 댓글에 대댓글을 작성할 수 있다. [= 본인의 댓글에는 대댓글을 작성하지 못함]
- 댓글 최대 개수는 10개이다.
- post 게시글의 댓글일 경우에는 COMMENT_PARENT_ID 은 NULL로 처리
- 대댓글 허용 범위 - 댓글1 - 대댓글1 - 대대댓글1 까지만 허용한다. 그 이후는 작성 불가
- comment id 부여는 다음과 같이 부여한다.
	- 0) 작성 순서 기준으로 차등 지정
	- 1) 부모가 있다(대댓글이다)
		- ex) 작성 시간 순 댓글1, 댓글2, 댓글2 - 대댓글1, 댓글3, 댓글1- 대댓글1, 댓글2- 대댓글2  
		- -> c001 , c002, c0021, c003, c0011, c0022 이런식으로 id 부여
	- 2) 부모가 없다(게시글의 댓글로만 이루어짐)
		- c001, c002, c003 ... 
## 6. Reaction 설계
	- RCT_ID : INT, PK - 반응 ID
	- RCT_STS : CHAR, L|D|N - 반응상태(좋아요/싫어요/미기입)
	- PST_ID: int, FK → POST.PST_ID
	- MEM_ID: int, FK → MEMBER.MEM_ID

제약조건
- 반응(REACT)는 1 post(게시물)에 MEMBER 1명당 하나만 작성 가능하다(좋아요/싫어요 중 택 1)
- 반응 수정 횟수 제한은 없다
- 반응은 좋아요/싫어요/누르지 않음 - 3개 중 반드시 하나는 만족해야 한다
- 반응 수정은 위에 말한 3가지 상태 중 하나를 만족하면서 다른 STATUS로 수정이 가능하다


## 7. 목록 ADT 설계
- 뭔지 모르겠어 erd 인가? 관계도?

- MEMBER : POST = 1 : 1 (필수 관계) // MEMBER 없이는 POST 가 존재할 수 없고, MEMBER는 POST 없이 존재 가능
- POST : COMMNET = 1 : M (종속 관계) 
- COMMNET(PARENT) : COMMENT(CHILD) = 1 : 1 // 부모 없이는 CHILD 댓글이 생성될 수 없다.
- POST : COMMENT
## 8. 엔터티 관계도

## 9. 삭제·상태 전이 규칙
- 삭제의 경우에는 삭제일 속성에 삭제일을 작성하고 나서 실제 물리 삭제하지 않고, 삭제된 댓글입니다 처럼 처리한려고
- 1) MEMBER 삭제(탈퇴)
  - MEMBER 가 작성한 POST 처리 - 삭제된 게시글입니다 처리 / POST에 달린 COMMENT 는 유지
  - MEMBER가 작성한 COMMENT 처리 - 삭제된 COMMENT 입니다 처리 / COMMENT에 달린 COMMENT는 유지
  - COMMENT 10개 제한 정책은 탈퇴 이후에도 유지 (10개 작성한 이후에 회원이 탈퇴해서 삭제된 댓글입니다 처리 되어도 POST에 추가로 댓글 달 수 없음)
	- 2) POST 삭제
	- POST 처리 - 삭제된 게시글입니다 처리 / POST에 달린 COMMENT는 유지
		- 3) COMMENT 삭제(탈퇴)
		- COMMNET 처리 - 삭제된 댓글입니다 처리 / COMMENT 에 달린 COMMENT 는 유지
## 10. 미결정 항목