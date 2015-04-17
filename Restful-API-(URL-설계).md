#URL Index
객체 | Class명 | URL
----|------|----
메인 | | /
사용자 | User | /user
구매자 | Customer | /user
판매자 | Seller | /user
쇼핑몰 | Shop | /s/{shop}
카테고리 | Category | /s/{shop}/{category}
상품 | Product | /s/{shop}/{category}/{product}
상품댓글 | Product Comment | /s/{shop}/{category}/{product}
게시판 | Board | /s/{shop}/{board}
게시글 | Article | /s/{shop}/{board}/{article}
게시글댓글 | Article Comment | /s/{shop}/{board}/{article}
카트 | Cart | /s/{shop}/cart
결제 | Payment | /s/{shop}/cart/payment
  
  
  
#URL 세부설계
###메인 페이지
* Path: /
* Controller: SignUpController

Controller | URL | Method | Function | Task
----|----|----|----|----
SignUpController | | / | GET | viewMainPage() | 메인 페이지
  
  
###사용자(User)

* Path: /user
* Controller: UserController, SignUpController, LoginController, LogoutController, MailAuthController
  
Controller | URL | Method | Function | Task
----|----|----|----|----
SignUpController | /user | GET | userGet(returnUrl) | 회원가입 양식 보기
SignUpController | /user | POST | userPost(userId, password, name, phone, address, returnUrl, shopUrl, shopPhone, bank, bankAccount, isSeller) | 회원가입 처리
UserController | /user/edit | GET | viewEditUserInfoPage() | 회원수정 양식 보기
UserController | /user/edit | POST | editUserInfo(password, name, phone, address, shopUrl, shopPhone, bank, bankAccount, isSeller) | 회원정보 수정
UserController | /user/delete | GET | processeUserPage() | 회원탈퇴 처리
LoginController | /user/login | GET | viewLoginPage(returnUrl) | 로그인 페이지 보기
LoginController | /user/login | POST | processLogin(userId, password) | 로그인 처리
LogoutController | /user/logout | GET | logOut() | 로그아웃 처리
MainAuthController | /user/mainAuth | GET | InvalidAccess() | 메일인증 부적절한 접근
MainAuthController | /user/mainAuth | POST | processMailAuth() | 메일인증 진행
