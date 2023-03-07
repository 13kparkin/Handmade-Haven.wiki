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

_______________________________________________________________________

## FauxTweets

### Create FauxTweets

* As a logged in user, I want to be able to post new FauxTweets.
  * When I'm on the `/new-fauxtweet` page:
    * I can write and submit a new FauxTweet.
      * So that I can share my thoughts and memes with my friends.

### Viewing FauxTweets

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent FauxTweets.
  * When I'm on the `/fauxtweets` page:
    * I can view the ten most recently posted FauxTweets.
      * So that I can read and interact with the thoughts and memes of my friends.

* As a logged in _or_ logged out user, I want to be able to view a specific FauxTweet and its associated FauxComments and FauxLikes.
  * When I'm on the `/fauxtweets/:id` page:
    * I can view the content of the FauxTweet, as well as the associated FauxComments and FauxLikes.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the FauxComments.

### Updating FauxTweets

* As a logged in user, I want to be able to edit my FauxTweets by clicking an Edit button associated with the FauxTweet anywhere that FauxTweet appears.
  * When I'm on the `/fauxtweets`, `/fauxtweets/:id`, or `/users/:id/fauxtweets` pages:
    * I can click "Edit" to make permanent changes to FauxTweets I have posted.
      * So that I can fix any errors I make in my FauxTweets.

### Deleting FauxTweets

* As a logged in user, I want to be able to delete my FauxTweets by clicking a Delete button associated with the FauxTweet anywhere that FauxTweet appears.
  * When I'm on the `/fauxtweets`, `/fauxtweets/:id`, or `/users/:id/fauxtweets` pages:
    * I can click "Delete" to permanently delete a FauxTweet I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
