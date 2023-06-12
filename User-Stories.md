
# User Stories

## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form. 
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.
### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages/modal to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages/modal: 
    * I can click on a Demo User button to log in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying all listings.
      * So that I can easily log out to keep my info secure.

## Cart
### Add To Cart
* As a user that is and isn't logged in, I should be able to add an item to the cart.
  * I can go to a listings page at `/item/:id` to add the item to my cart
### Update Cart
* As a user I should be able to use the cart dropdown modal or `/cart` page to update the number of items I want in my cart
  * The total should be updated when adding/removing items.
### View Cart
* As a user logged in or not I should be able to view my cart
  * I can drop down the cart modal to view my cart
  * I can go to the `/cart` page to view my cart
### Deleting cart
* As a user logged in or not, I should be able to delete items from my cart
  * I can click 'remove' to remove an item from the cart.
  * The total updates when I delete an item from my cart.

## Listing
### Create Listing
* As a logged-in user I can create a listing
  * I should be able to add an image, title, price, and description for my listing
### View Listing
* As a user logged in or not, I should be able to view a listing
  * The listing should contain the images, title, price, and description easily viewable 
### Update Listing
* As a user logged in, I should be able to update my own listings
  * The form should be prepopulated with the title, price, and description that I can edit
  * Pressing "update" will update the changed fields with the new information
### As a user logged in, I should be able to delete my own listings
 * pressing delete on a listing I own should open up a prompt modal asking if I want to delete this item
   * clicking yes will delete the item and remove it from the site
   * clicking cancel will close the prompt and keep the listing there

## Reviews
### View Reviews
* As a user logged in or not, I should be able to view reviews
  * Going to a listing should have reviews show for the item if there are any that were created for it.
### Add Review
* As a logged-in user, I should be able to leave a review for an item that is not my own
  * pressing "leave a review should pop up a modal that prompts me to leave a review and give it a star rating
  * clicking "post Review" will create the review and populate it onto the store
### update Review
* As a logged-in user, I should be able to update my own reviews
  * clicking "update review" should bring up a modal pre-populated with my review and star rating
  * clicking "update" on the modal will update the rating and review description
### Delete Review
* As a logged-in user, I should be able to delete my own reviews
  * clicking "Delete" should bring up a modal that asks if I want to delete my review
  * clicking "yes" should delete the review and remove it from the listing.

## Likes
### Like an Item
* As a logged-in user, I should be able to like items
 * Liking an item adds it to my `/liked-items`
### Unlike an Item
* As a logged-in user, I should be able to unlike an item
  * Unliking an item removes it from my `/liked-items`

## Follow
### Follow Shop
* As a logged-in user, I should be able to follow a shop
  * clicking "Follow shop" should add the shop to `/followed-shops` list.
### Unfollow Shop
* As a logged-in user, I should be able to unfollow a shop
  * clicking "unfollow shop" should remove it from my `/followed-shops` list.




