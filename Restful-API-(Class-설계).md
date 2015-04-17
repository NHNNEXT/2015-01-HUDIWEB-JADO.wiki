#Class 설계
  
###사용자(User)
```
class User {
	protected String userId;
}
```
  
###구매자(Customer)
```
class Customer extends User {
	private String password;
	private String name;
	private String phone;
	private String address;
	private Timestamp insertTime;
	private Timestamp updateTime;
	private String emailValidateStatus;
}
```
  
###판매자(Seller)
```
class Seller extends User {
	private String shopUrl;
	private String bank;
	private String bankAccount;
}
```
  
###쇼핑몰(Shop)
```
class Shop {
	private String url;
	private String title;
	private String phone;
	private String banner_url;
	private String main_url;
	private String logo_url;
	private String footer;
	private String theme;
}
```
  
###카테고리(Category)
```
class Category {
	private int id;
	private String name;
	private String shopUrl;
	private List<Product> products;
}
```
  
###상품(Product)
```
class Product {
	private int id;
	private int categoryId;
	private String name;
	private int price;
	private int stock;
	private String imgUrl;
	private String desc;
	private String insertTime;
	private List<ProductComment> comments;
}
```
  
###상품 댓글(Product Comment)
```
class ProductComment {
	private int productId;
	private String userId;
	private String commentTime;
	private String content;
}
```
  
###게시판(Board)
```
class Board {
	private String shopUrl;
	private String name;
	private List<Article> articles;
}
```
  
###게시글(Article)
```
class Article {
	private String shopUrl;
	private String boardName;
	private String title;
	private String content;
	private Timestamp articleTime;
	private List<ArticleComment> comments = null;
}
```
  
###게시글 댓글(Article Comment)
```
class ArticleComment {
	private String shopUrl;
	private String articleTitle;
	private String boardName;
	private String userId;
	private Timestamp commentTime;
	private String content;
}
```
  
###카트(Cart) - 미완성
```
class Cart {
	private String shopUrl;
	private String userId;
}
```
    
###결제(Payment) - 미완성
```
class Payment {

}
```
  