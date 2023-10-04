# Users

##  Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
##  Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

##  Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent listings.
      * So that I can easily log out to keep my information secure.

##  Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.



# **Listings -Full CRUD- Feature One**

##  Landing Page - List of All Listings
* As a site visitor or authenticated user, I want to see a list of listings I can buy from with a thumbnail image, address, and ratings.

##  View Listings Details
* As a site visitor or authenticated user, I want to see a banner on the listing's details page with:
  * The name and address
  * Ratings/reviews, category, working hours
  * Description and reviews 

##  Create/add a listing
* As an authenticated user, I want to create a listing to include in the listing directory.
* As an authenticated user, if I make a mistake while creating a listing, I want useful error messages (a.k.a. validation).
* As an authenticated user, when I successfully create a listing, I want to see its details page immediately.

##  Manage listings
* As an authenticated user, I want to be able to view the listings that I own in one place.
* As an authenticated user, I want to be able to update a listing that I own.
* As an authenticated user, I want to be able to remove a listing that I own from the Yap directory.
* As an authenticated user, if I own no listings, I want to see a friendly message prompting me to add one.

##  Update a listing
* As an authenticated user, I want to update a listing that I own.

##  Delete a listing
* As an authenticated user, I want to delete a listing that I own.
* As an authenticated user, I want to be prompted to confirm deleting a listing before it happens.

# **Reviews -Full CRUD- Feature Two**

## View Rating and Reviews
* As a site visitor or authenticated user, when viewing the landing page, I want to see the rating of each listing (average rounded to 1 decimal place).
* As a site visitor or authenticated user, when viewing the listing detail page, I want to see the average rating for the listing rounded to the nearest single decimal place, followed by the number of reviews posted for that listing.
* As an authenticated user, if there are no reviews yet, I should see a prompt encouraging me to leave the first review.
* As an authenticated user, I should only be able to leave a review if I have not left a review on the listing or if I am not the owner of the listing.
* As a site visitor or authenticated user, when viewing the listing detail page, I want to see the reviews posted for the listing with:
  * User's first name
  * Date of review
  * User's review in text and in stars

## Create a review
* As an authenticated user, when viewing a listing's details, I want to leave a review about that listing.
* As an authenticated user, when posting a review, I want to set a star rating from 1 to 5.
* As an authenticated user, when posting a review, if I forgot to enter text or a rating for the message, I want to see a friendly error.

## Manage Reviews
* As an authenticated user, I want to be able to view the reviews that I have posted in one place.
* As an authenticated user, I want to be able to update a review that I posted.
* As an authenticated user, I want to be able to remove a review that I own from the listing's detail page.

## Update a Review
* As an authenticated user, I want to update a review that I posted.

## Delete a Review
* As an authenticated user, I want to delete a review that I posted.
* As an authenticated user, I want to be prompted to confirm deleting a review before it happens.



