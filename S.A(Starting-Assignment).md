# 내일배움캠프 A-3팀(M.S.G) 1차 프로젝트 S.A.

## 1. 프로젝트 제목 및 간단한 설명
### 고구마캣
저희 프로젝트 제목은 고구마캣입니다.
고구마캣은 평소 자주 사용하지는 않지만 누군가에게는 필요할 수도 있는 물건을 타인에게 빌려주고 돈을 버는 플랫폼입니다.

## 2. 와이어프레임
![고구마캣_1로그인](https://user-images.githubusercontent.com/90334610/167084274-254f2968-cf64-460e-8bab-fc74f10bfd7b.png)
![고구마캣_2회원가입](https://user-images.githubusercontent.com/90334610/167084302-859e8c32-801a-4d48-a4e4-97241dad0dbf.png)
![고구마캣_3프로필](https://user-images.githubusercontent.com/90334610/167084319-76850f7e-d141-46f4-be05-d7bbf35f9987.png)
![고구마캣_4프로필수정](https://user-images.githubusercontent.com/90334610/167084346-1a5b0d43-7188-4ed4-b03f-14a69b49f2f3.png)
![고구마캣_5메인](https://user-images.githubusercontent.com/90334610/167084368-27f763f2-0cc7-47ba-ae33-f8cec7455bf6.png)
![고구마캣_6검색](https://user-images.githubusercontent.com/90334610/167084380-a28f476f-919d-4f8d-97c0-21982cb3e162.png)
![고구마캣_7내용](https://user-images.githubusercontent.com/90334610/167084440-a4d57ed4-13eb-413a-bd2f-8aa7a413ed6a.png)
![고구마캣_8살래요_판매자](https://user-images.githubusercontent.com/90334610/167084454-735b708f-0a92-4ac8-8974-185c20de2944.png)
![고구마캣_9상품등록](https://user-images.githubusercontent.com/90334610/167084458-b3a7cd9f-b1aa-455d-b74b-b76c1b48ca96.png)

## 3. 개발해야 하는 기능들
|기능|method|URL|request|response|
|----------|---|---|---|---|
|로그인|post|/sign_in|{username_give: username,password_give: password}|메인페이지로 이동|
|회원가입|post|/sign_up/save|{username_give: username,password_give: password,nickname_give: nickname,address_give: address}|회원가입이 완료 되었습니다 메세지|
|아이디 중복확인|post|/sign_up/check_dup|{username_give: username}|아이디 중복확인|
|닉네임 중복확인|post|/sign_up/check_dup_nick/{nickname_give: nickname}|닉네임 중복확인|
|상품목록 전체 조회|get|/posts||상품 리스트|
|검색 상품 목록 전체 조회|get|/search|query={검색어}|검색 결과 상품 리스트|
|상품 등록|post|/posts|{post_id_give: post_id, title_give: title, img_url_give: img_url, price_give: price, content_give: content, username_give: username, x_give: x(경도), y_give: y(위도), address_title_give: address_title , address_give: address}|상품 등록 완료 메세지|
|관심 상품 등록|post|/likes| {post_id_give: post_id, username_give: username}|관심 상품 등록 완료 메세지|
|클릭한 특정 상품 보여주기|get|/posts/<post_id>||선택한 상품|
|상품 수정|post|/posts/update|{post_id_give: post_id, title_give: title, img_url_give: img_url, price_give: price, content_give: content, username_give: username, x_give: x(경도), y_give: y(위도), address_title_give: address_title , address_give: address}|상품 수정 완료 메세지|
|상품 삭제|post|/posts/delete|{post_id_give: post_id}|상품 삭제 완료 메세지

## 4. 업데이트된 기능들
지난 미니 프로젝트에는 게시물 조회, 검색, 등 기능, 그리고 날씨 api를 사용하였습니다.
이번 프로젝트에서는 로그인, 회원가입 기능과 게시물을 조회, 등록, 검색, 삭제, 수정 가능을 구현할 예정입니다. 그리고 지도 api를 다양하게 활용할 예정이고, 다양한 소셜로그인도 구현해 볼 생각입니다.
## 5. 팀원 별 기능 분배
- 승호님: 로그인, 회원가입
- 우남님: 채팅
- 호인님: 상품 등록
- 홍서님: 메인페이지, 검색 


