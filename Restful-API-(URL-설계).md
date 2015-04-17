#URL Index
객체 | Class명 | URL
----|------|----
사용자 | User | /user
구매자 | Customer | /user
판매자 | Seller | /user
쇼핑몰 | Shop | /{shop}
카테고리 | Category | /{shop}/{category}
상품 | Product | /{shop}/{category}/{product}
상품댓글 | Product Comment | /{shop}/{category}/{product}
게시판 | Board | /{shop}/{board}
게시글 | Article | /{shop}/{board}/{article}
게시글댓글 | Article Comment | /{shop}/{board}/{article}
카트 | Cart | /{shop}/cart
결제 | Payment | /{shop}/cart/payment

  
  
  
#URL 세부설계
###사용자(User)

* Path: /user
* Controller: UserController, SignUpController, LoginController, LogoutController, MailAuthController
* URL
  
URL | Method | Function | Task
----|----|----|----
/user | GET | userGet(returnUrl) | 회원가입 양식
/user | POST | userPost(userId, password, name, phone, address, returnUrl, shopUrl, shopPhone, bank, bankAccount, isSeller) | 회원가입
