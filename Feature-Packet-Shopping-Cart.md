## Models

* Shopping Cart

    * id INTEGER [PK]
    * product_id INTEGER FOREIGN KEY REFERENCES Products(id)
    * user_id INTEGER FOREIGN KEY REFERENCES Users(id)

## Endpoints/Routes

* ```POST /users/:user_id/carts``` Add a listing to a cart
* ```PUT /users/:user_id/carts``` Update a cart listing purchase quantity
* ```DELETE /users/:user_id/carts``` Remove a listing from a cart
* ```GET /users/:user_id/carts/:cart_id``` Get a user's cart

## Templates

* ```empty_cart.html``` Default page, empty cart with no products
* ```full_cart.html``` A cart with items added
