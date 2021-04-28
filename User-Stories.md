## Viewing site (as unauthorized user)
* When I'm on the `/home` page:
  * I would like to be able to view posts.
  * I would like to be able to view comments.
  * I would like to be able to search posts, by title or tag. (Bonus: search by comments.)
  * I would like to have a 'Login/Create Account' button on the navigation bar.
  * If I want to interact with the website in a way that requires login, I will be redirected to a `/sign-in` page.

## Logging in
* When I'm not logged in, I should see that the Login page is available at top of the navigation.
* When I try to perform an action that requires authentication, I should be redirected to the Login page.
* On the Login page, I should see a form that allows me to enter my email and password.
* Upon successful authentication, I should automatically be logged in and redirected to the homepage.
* If I don't have an account already, I should be given the option to create an account via a button that links to the Signup page.

## Sign up
* As an unregistered user, I want to be provided with a form to easily enter my desired username, email and password.
  * Any errors in my password authentication, or if my username is not unique, will be presented to me clearly in order for me to fix those errors.
* Upon successful completion of the Signup form, I will automatically be logged in and redirected to the home page.
* Now I should have access to actions that require authentication.

## Creating post
* When I'm not logged in, I should not be able to create a post.
  * If I try to do so, I should be redirected to the Login page.
* If I'm logged in and I want to create a post, I want to be presented with an easily viewable button that redirects me to a post creation page.
* On the post creation page, I want to be able to define my post title, tags, fill-in body, and have the option to add an image via URL.
* If my post does not have a title or body, and I try to submit my post, I should receive an error(s) reminding me that those fields are required for a post submission.
  * If I have any errors in my form, I should see the list of my errors displayed above my form.
* Once my post is completed correctly, I can click a submission button and be redirected to a page displaying my newly created post (I should also see comments here in the future).
* I can leave this page by clicking in the navigation.

## Commenting
* When I'm not logged in, I should not be able to create a comment.
  * If I try to do so, I should be redirected to the Login page.
* I will click on the comments button attached to the post I'm interested in commenting on, and I should be redirected to the comments page for that post.
* On the comments page, I can view other users' comments, as well as open up a text field to submit my own comment.
  * If I try to submit a comment with no text, I should receive an error and be asked to try again.
* Once I have filled out the comment text field, and clicked the submit comment button, my comment should be displayed at the bottom of the comment page.

## Searching
* I want searching to be available at all times/from any page via the navigation bar.
* I would like the search form to be a simple text field and submit button.
* When I type my input into the field and click the search button, I would like to be redirected to a page displaying all my search results.
* Search results should contain posts whose body text, title, or tags match my search query.
* From the results page, I should be able to click on any post to view it and it's comments.

