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
  
###샵(Shop)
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

