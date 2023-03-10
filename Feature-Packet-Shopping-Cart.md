## Models

* Shopping Cart

    * id INTEGER [PK]
    * product_id INTEGER FOREIGN KEY REFERENCES Products(id)
    * user_id INTEGER FOREIGN KEY REFERENCES Users(id)

## Endpoints/Routes

* ```POST /users/:user_id/carts```