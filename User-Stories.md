# User Stories

## Session

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password, and optional profile picture on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form, so that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the log-in form, so that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.

### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user, so that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the landing page, so that I can easily log out to keep my information secure.

## Stores

### Get all Stores
- As an unregistered or unauthorized user on `/stores`, I want to be able to view a list of all products.

### Get Products by store
- As an unregistered or unauthorized user on `/stores/:store_id`, I want to be able to view its details and its listed products.

### Create a store
- As an unregistered and unauthorized user, I should be redirected when I attempt to access the form to create a Store.
- As a registered and authorized user on `stores/:store_id/create`, I want to be able to access the create Store form by selecting a link in my User nave options from any page.
  - I would like to be able to submit image files of certain extensions as a required image file input for a Product.
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries so that I can try again without needing to refill forms I entered valid data into.
  - I would like to be redirected to the details page of the newly created Store upon success.

### Update a Store
- As an unregistered or unauthorized user, I should be redirected when I attempt to access the form to edit a Store by id.
- As a registered and authorized user on `/stores/:store_id/update`, I want to be able to access the update Store form from a link in its details page.
  - I would like to be able to submit image files of certain extensions as an optional image file input for a Product.
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries so that I can try again without needing to refill forms I entered valid data into.
  - I would like to be able to add or remove products from the store.
  - I would like to be redirected to the details page of the newly updated Store upon success.

### Delete a Store
- As an unregistered or unauthorized user, I should be redirected when I attempt to access deleting a Store by id.
- As a registered user and creator of that Store, I should be able to select a delete link to that Store through either its details.
  - When the delete link is selected, I should be given a modal to confirm the action with the option to cancel or delete.
  - I want to the product records to persist separately in case I wish to use them in another store.
  - Upon successful deletion of the Product, I should be redirected to my store page with the deleted product unmounted.

## Products

### Get Products by User id
- As a registered and authorized User, I want to be able to access a list of product records I've created whether or not they are in a store
 - Other users can only see Products that I've put into a Store.

### Get Product details
- As an unregistered or unauthorized user on `/products/:product_id`, I want to be able to view the details of a product.
- As a registered user that did not create the product, I want to be able to select an option to add to cart, with an indication that a customer cart is a future / in progress feature.
- As a registered and authorized user and the creator of that Product record, I want to see a link to go to that product's update form.

### Create a Product
- As an unregistered and unauthorized user, I should be redirected when I attempt to access the form to create a Product.
- As a registered and authorized user on `stores/:store_id/products/create`, I want to be able to access the create Product form by selecting a link in my store.
  - I would like to be able to submit image files of certain extensions as a required image file input for a Product.
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries so that I can try again without needing to refill forms I entered valid data into.
  - I would like to be redirected to the details page of the newly created product upon success.

### Update a Product
- As an unregistered or unauthorized user, I should be redirected when I attempt to access the form to edit a Product by id.
- As a registered and authorized user on `/products/:product_id/update`, I want to be able to access the update Product form by selecting a link in my store or on that Product's details page.
  - I would like to be able to submit image files of certain extensions as an optional image file input for a Product.
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries so that I can try again without needing to refill forms I entered valid data into.
  - I would like to be redirected to the details page of the newly created product upon success.

### Delete a Product
- As an unregistered or unauthorized user, I should be redirected when I attempt to access deleting a Product by id.
- As a registered user and creator of that product, I should be able to select a delete link to that Product record through either its element within the seller's store or from the Product details page.
  - When the delete link is selected, I should be given a modal to confirm the action with the option to cancel or delete.
  - Upon successful deletion of the Product, I should be redirected to my store page with the deleted product unmounted.

## Carts

### See the contents of a Cart
- as registered and authorized user on `/users/:user_id/cart`, I want to be able to view a list of all products.

### Create a Cart
- As an unregistered and unauthorized user, I should be redirected when I attempt to access the form to create a Cart.
- As a registered and authorized user on `/users/:user_id/cart`, I want to be able to access the create Cart form by selecting a link in a Product details page.
  - I would like to be able stay on the Product page or go to the Cart.
  - I would like to be able to ajust the quantity to be added to the Cart from the Product details page or from the Cart form.
  - I would like to be redirected to the details page of the newly created cart if i wish to continue the purchase.

### Update a Cart
- As an unregistered or unauthorized user, I should be redirected when I attempt to access the form to edit a Cart by user_id.
- As a registered and authorized user on `/users/:user_id/cart`, I want to be able to access the update Cart form by selecting a link in my store or on that Product's details page or from the Nav bar.
  - I want to see the details of the cart including product images
  - I want to be able to adjust quantity with it defaulting to my initial selection either in Cart or on Product details.
  - I want to be able to remove Products from the Cart altogether.

### Delete
- As an unregistered or unauthorized user, I should be redirected when I attempt to access deleting a Cart by id.
- As a registered user and creator of that Cart, I should be able to select an empty-cart link through its details page.
  - When the empty-Cart link is selected, I should be given a modal to confirm the action with the option to cancel or continue.
  - Upon successful deletion, the Cart and its associated Purchases relationships are deleted. The cart page shows empty indicating that the user has no selected Products for to purchase.

# Future implementation

## Reviews

### Get all Reviews for a Product
- As an unregistered or unauthorized user, I want to be able to view a list of all reviews for a Product through the details page for that Product with its details on `/products/:product_id`.

### Create a Review
- As a an unregistered user, I should either not see the link to the create review form, or it should only return an error instructing signup in order to create reviews.
- As a registered user, I want to be able to access the create Review modal on the details page of the product on `/products/:product_id`.
  - I want to be able to create a review for a product without having to navigate away
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries so that I can try again without needing to refill forms I entered valid data into.
    - I want the option to close the form and return to the details page
    - I want to score the product with a required star/scale rating
    - I want the option to leave a comment explaining the rating
      - When I successfully submit a review, I should see my scale rating affect the aggregate rating of a product on its details page without refreshing.
      - If I have left a comment, I want to see it added to the reviews with its associated rating to the product's details page without refreshing.

### Update a Review
- As an unregistered or unauthorized user, I should be redirected if I try to access the route to edit a Review by its id.
- As a registered user and creator of a Review, I want to be able to see the option to update a Review that I've created through a modal on the associated Product's details page on `/products/:product_id`.
- As a registered user that has left Reviews, their Reviews with links to edit them on their respective Product pages will available through a User authorized route.
- As a registered user that has left only a rating but not a comment, a link instructing me to add a comment to my Review will link to the edit Review modal.
- As a registered user,
  - I want to be able to edit a review for a product without having to navigate away
    - I would like the values of the rating and comment populate with the current values of the record.
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries so that I can try again without needing to refill forms I entered valid data into.
    - I want the option to close the form and return to the details page with edits.
    - I want to score the product with a required star/scale rating.
    - I want the option to leave the rating and remove the comment string.
      - When I successfully submit an edit, I should see my scale rating affect the aggregate rating of a product on its details page without refreshing.
      - If I have left a comment, I want to see it added to the reviews with its associated rating to the product's details page without refreshing.
        - I want to be able to edit a review for a product and see its update persist on the page without having to refresh.

### Delete a Review
- As an unregistered or unauthorized user, I should be redirected if I try to access the route to delete a Review by its id.
- As a registered and authorized user and creator of a Review, an option to delete a review will render an alternate modal asking for confirmation of the delete.
  - I want to be able to either complete the delete or return to the edit Review modal.
    - Upon successful deletion, my Review should unmount from the page without having to refresh.