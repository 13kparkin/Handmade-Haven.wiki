
### Models:

- Product: 
  - name (string)
  - image (array of obj's)
  - price (float)
  - description (string)
  - seller information (obj)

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


### Endpoints/Routes:
- `GET /products`: Display a visually appealing and easy-to-read format list of available products with their name, image, and price.

```
 {
  "products": [
    {
      "id": 1,
      "name": "Product 1",
      "description": "This is the first product",
      "category": "Category 1",
      "price": 100,
      "quantity": 10,
      "created_at": "2022-03-01",
      "updated_at": "2022-03-02",
      "seller_id": 1,
      "images": [
        {
          "id": 1,
          "url": "https://example.com/image1.jpg",
          "preview": true
        },
        {
          "id": 2,
          "url": "https://example.com/image2.jpg",
          "preview": false
        }
      ]
    },
    {
      "id": 2,
      "name": "Product 2",
      "description": "This is the second product",
      "category": "Category 2",
      "price": 200,
      "quantity": 5,
      "created_at": "2022-03-03",
      "updated_at": "2022-03-04",
      "seller_id": 2,
      "images": [
        {
          "id": 3,
          "url": "https://example.com/image3.jpg",
          "preview": true
        },
        {
          "id": 4,
          "url": "https://example.com/image4.jpg",
          "preview": false
        }
      ]
    }
  ]
}
```

- `GET /products/:id`: Display details of the selected product with its name, image, price, description, and seller information. Allow the user to add the product to their shopping cart.

``` 
{
  "id": 1,
  "name": "Example Product 1",
  "images": [
    {
      "id": 1,
      "url": "https://example.com/products/1-1.jpg",
      "preview": true,
      "product_id": 1
    },
    {
      "id": 2,
      "url": "https://example.com/products/1-2.jpg",
      "preview": false,
      "product_id": 1
    },
    {
      "id": 3,
      "url": "https://example.com/products/1-3.jpg",
      "preview": false,
      "product_id": 1
    }
  ],
  "price": 19.99,
  "description": "Lorem ipsum dolor sit amet",
  "seller": {
    "id": 1,
    "name": "Example Seller",
    "email": "seller@example.com",
    "phone_number": "123-456-7890"
  }
}
```

- `GET /products/new`: Display a form with fields for the product's name, description, image, price, and other details for a seller to add a new product.

- `POST /products`: Upon successful submission of the new product form, add the new product to the website and redirect to the /products/:id page.

- `GET /products/:id/edit`: Display a form pre-populated with the current values for the selected product for a seller to edit an existing product.

- `PUT /products/:id`: Upon successful submission of the edit product form, update the product on the website and redirect to the /products/:id page.

- `DELETE /products/:id`: Prompt the seller to confirm that they want to delete the product. Upon confirmation, remove the product from the website and redirect to the /products page.

### Templates:
- `products.html`: Display a list of available products with their name, image, and price.

- `product_details.html`: Display details of the selected product with its name, image, price, description, and seller information. Allow the user to add the product to their shopping cart.

- `new_product.html`: Display a form with fields for the product's name, description, image, price, and other details for a seller to add a new product.

- `edit_product.html`: Display a form pre-populated with the current values for the selected product for a seller to edit an existing product.

### Wireframes or sketches:
- A wireframe for the /products page displaying a list of available products with their name, image, and price.

- A wireframe for the /products/:id page displaying details of the selected product with its name, image, price, description, and seller information.

- A wireframe for the /products/new page displaying a form with fields for the product's name, description, image, price, and other details for a seller to add a new product.

- A wireframe for the /products/:id/edit page displaying a form pre-populated with the current values for the selected product for a seller to edit an existing product.