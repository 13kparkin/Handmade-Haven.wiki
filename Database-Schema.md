```
Table users {
  id int[PK]
  username string
  email string
  password string
}

Table products {
  id int[PK]
  name string
  description string
  category string
  price int
  quantity int
  created_at date
  updated_at date
  seller_id int [ref: > users.id]
}

Table product_images {
  id int[PK]
  url string
  preview bool
  product_id int [ref: > products.id]
}

Table reviews {
  id int[PK]
  user_id id [ref: > users.id]
  product_id int [ref: > products.id]
  comment string
  stars int
  created_at date
  updated_at date
}

Table shopping_cart {
  id int[PK]
  product_id int [ref: > products.id]
  user_id int [ref: > users.id]
}
```
![image](https://user-images.githubusercontent.com/101071625/223858081-3615ae40-863a-4b60-a24c-2d7aa71db8b4.png)

