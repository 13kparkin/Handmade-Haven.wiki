### View Listing 
As a user, I want to view a list of available products on the website.

Description:
When I navigate to the /products page, I want to see a visually appealing and easy-to-read format list of available products. Each product should be displayed with its name, image, and price. I can click on a product to view its details on the /products/:id page, where I can see the product's name, image, price, description, and seller information. The /products/:id page also allows me to add the product to my shopping cart.

Acceptance Criteria:

- I expect the product listings to be displayed in a visually appealing and easy-to-read format.
- Each product should be displayed with its name, image, and price.
- I expect that clicking on a product will take me to the /products/:id page.
- The /products/:id page should display the product's name, image, price, description, and seller information.
- The /products/:id page should allow me to add the product to my shopping cart.

### Create Product 
As a seller, I want to add a new product to the website.

Description:
When I navigate to the /products/new, I want to see a form with fields for the product's name, description, image, price, and other details. I will fill out the form with the product's details and submit it to add the product to the website.

Acceptance Criteria:

- I expect the /products/new page to have a form with fields for the product's name, description, image, price, and other details.
- I expect the form to validate the input and display error messages if any fields are missing or invalid.
- Upon successful submission, I expect the new product to be added to the website and displayed on the /products page.

### Update Product 
As a seller, I want to edit an existing product on the website.

Description:
When I navigate to the /products/:id/edit, I want to see a form pre-populated with the current values for the selected product. I will edit the product's name, description, image, price, and other details and submit the form to update the product on the website.

Acceptance Criteria:

- I expect the /products/:id/edit page to display a form pre-populated with the current values for the selected product.
- I expect the form to validate the input and display error messages if any fields are missing or invalid.
- Upon successful submission, I expect the updated product to be displayed on the /products/:id page.

### Delete Product 
As a seller, I want to delete an existing product from the website.

Description:
When I navigate to the /products/:id page, I want to be able to click on a delete button to remove the product from the website. Clicking on the delete button should prompt me to confirm that I want to delete the product. Upon confirmation, the product should be removed from the website and no longer displayed on the /products page.

Acceptance Criteria:

- Clicking on the delete button should prompt me to confirm that I want to delete the product.
- Upon confirmation, I expect the product to be removed from the website and no longer displayed on the /products page.