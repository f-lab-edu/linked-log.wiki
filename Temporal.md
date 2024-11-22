

member

member_category

category



post

comment

postlist

chattingroom



회원가입
 dto : {아이디, 비밀번호, 닉네임, 이메일, 전화번호, 골드, 회원 등급, 프로필 사진}
 controller : /signup (post)
 service : 골드 0으로 초기화, 비밀번호 암호화, 이메일 parsing, 전화번호 parsing, 
repository에 save 
 
(challange) : 프로필사진 파일경로 자체를 db에 저장 -> AWS S3에 저장으로 변경 


로그인
 dto : {아이디, 비밀번호}
 controller : /login (post)
 service : jwt 방식으로 로그인 
 (challange) : access token, refresh token
 
로그아웃
 1차 : front에서 세션 삭제 가정 (backend에서 구현 필요 X)
 (challange) : spring security blacklist -> Redis 저장 


메인페이지 카테고리 
 controller : / (get)
 service :  
 if(jwtToken) -> 사용자 선호 카테고리 리스트(페이징) -> select from member_category where userId := 
 else -> 다른 기준(인기순 or 개설순 etc ) (페이징) -> select from member_category order by 
 dto : { [ . . . 카테고리 아이디, 카테고리 이름, (count)]}

(challenge) : 각 category의 post count 까지 dto에 포함



메인페이지 검색 
 requestParam : 검색어 
 controller : /search?keyword= (get)
 service : 
	포스트 리스트 제목기준(페이징) -> select from post where title like %keyword%
dto : { [ . . . 포스트 아이디, 포스트 제목, 작성자, 내용 일부, 카테고리]}

(challenge) : 제목기준 + 내용기준 통합하고나서 페이징


마이페이지 
 controller : /mypage ( 식별자를 jwt token에서 추출 ) (get)
 service :  
	select nickname, profile_img, gold from member where userId :=
	select count from post where userId := 
	 select count from comment where userId :=

dto : {닉네임, 프로필 사진, 나의 작성 글 count, 나의 작성 댓글 count, 골드}

마이페이지 회원정보
 controller : /mypage/userinfo ( 식별자를 jwt token에서 추출 ) (get)
 service : 

마이페이지 나의 작성 글
 controller : /mypage/post  ( 식별자를 jwt token에서 추출 ) (get)
 service : 내가 작성한 포스트 리스트 시간 역순 (페이징) -> select from post wherewhere userId := order by time desc
 dto : { post 아이디, post 제목, post 작성일, 카테고리 }

마이페이지 나의 작성 댓글
 controller : /mypage/comment  ( 식별자를 jwt token에서 추출 ) (get)
 service : 내가 작성한 댓글 리스트 시간 역순 (페이징) -> select from comment wherewhere userId := order by time desc
 dto : { post 아이디, comment 내용, comment 작성일 }


캐시 충전




카테고리별 포스트 목록
 controller : category?name= /list  (get)
 service : 카테고리별 포스트 시간 역순 (페이징) -> select from post where category := order by time desc
 dto : { [ . . . 포스트 아이디, 포스트 제목, 작성자, 내용 일부, 카테고리, 유료 여부]}


포스트 열람
 controller : /post/detail&id= (get)
 service :  
  if (bought) -> select from post join comment join image where id :=
  else "결제하시겠습니까?" 
 dto : { 포스트 아이디, 카테고리, 포스트 제목, 작성일, 작성자, 내용, 이미지 경로, 댓글, 조회수}

포스트 쓰기
dto : {카테고리, 제목, 작성자, 내용, 이미지 경로, 조회수, 유료 여부}
controller : /category?name= /write (post)
service : 카테고리 param으로 받기, 작성자 jwt_token에서 추출, 조회수 0으로 초기화


유료 포스트 결제
 controller : /post/detail&id:= /b


댓글 쓰기 
dto : {카테고리, 제목, 작성자, 내용, 이미지 경로, 조회수, 유료 여부}
controller : /category?name= /write (post)
service : 카테고리 param으로 받기, 작성자 jwt_token에서 추출, 조회수 0으로 초기화



채팅룸 - 일반 목록
 controller : /chat  (get)
 service :  채팅룸 목록 (페이징) -> select from chat_room where category := order by {미정}
 접속 인원수 추출 
 dto : { [ . . . 채팅룸 아이디, 채팅룸 제목, 개설자, 총 인원, 접속 인원]}


채팅룸 - 나의 목록 
 controller : /chat  ( 식별자를 jwt token에서 추출 ) (get)
 service :  채팅룸 목록 (페이징) -> select from chat_room where userId :=  order by create_time desc
 접속 인원수 추출 
 dto : { [ . . . 채팅룸 아이디, 채팅룸 제목, 개설자, 총 인원, 접속 인원]}
 
채팅룸 개설
 dto : {카테고리, 제목, 작성자, 내용, 이미지 경로, 조회수, 유료 여부}
 controller : /category?name= /write (post)
 service : 카테고리 param으로 받기, 작성자 jwt_token에서 추출, 조회수 0으로 초기화

채팅룸 입장




관리자 회원 목록 보기 
 controller : /admin/user  ( 식별자와 role을 jwt token에서 추출 ) (get)
 service :  유저 목록 (페이징) -> select from member where userId :=  order by
 접속 인원수 추출 
 dto : { [ . . . 채팅룸 아이디, 채팅룸 제목, 개설자, 총 인원, 접속 인원]}

관리자 회원 검색 
 requestParam : 검색어 
 controller : /admin/user?keyword= (get)
 service : 
	유저목록 제목기준(페이징) -> select from member where title like %keyword%
dto : { [ . . . 포스트 아이디, 포스트 제목, 작성자, 내용 일부, 카테고리]}

(challenge) : 제목기준 + 내용기준 통합하고나서 페이징

관리자 회원 권한 변경

관리자 카테고리 추가/삭제

관리자 










