# User Stories

## Login
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
* How will a user login?
  * User will login via email and password
* What routes should we use for login?
  * User will login via `/login` route
* Where should the user be redirected after login?
  * User will be redirected to `/trees`
* Will we allow OAuth authentication via a third party?
  * Not yet -- maybe in a future story
* What happens if the user doesn't exist/enters bad credentials?
  * Display the message "Invalid climber credentials :( Please try again."
* Should this story include allowing a user to reset their password?
  * Not yet -- maybe in a future story
* Should logging in use session-based or use token-based authentication?
  * We will use session-based auth

### Acceptance Criteria
**Given** that I'm a logged-out user and
1. **When** I'm on the `/login` route
    * **Then** there will be a login form with an email and password field and a "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password combination and the "Login" button
    * **Then** at the top of the form, I will see a red message "Invalid climber credentials :( Please try again."
3. **When** I try to fill out the form with a valid email and password and press the "Login" button
    * **Then** I will be redirected to my profile page at `/users/:id` route.
4. **When** I try to navigate to any route on GoodTrees
    * **Then** I will be redirected to the `/login` route

**Given** that I am a logged-in user
1. **When** I refresh a page
    * **Then** I will still be logged in and stay on that page

## Sign Up
As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access GoodTrees**.

### Questions
* Will the user enter a username and an email address to signup?
  * User will enter a username and email address to signup.
* Will we confirm their password during signup?
  * User will confirm the password through a confirm password field.
* What route should we use for signup?
  * `/signup`
* Where should the user be redirected after signup?
  * Personal profile page `/users/:id` that will include personal “Forests”
* Should we show something different because there will be no trees in the forest?
  * Show an extra link in the middle of the page that redirects to `/trees` with an invitation to "Find trees to add to your forest!".
* Will we allow OAuth authentication via a third party?
  * Stretch Goal - yes but will be using sessions object in MVP
* What happens if the user with the username or email already exists?
  * Use express middleware to send error to a front end error display text field
* What happens if the user enters the wrong password confirmation?
  * Use express middleware to send error to a front end error display text field

### Acceptance Criteria
**Given** that I'm a logged-out user and
1.  **When** I'm on the `/login` route
    * **Then** there will be a login form with an email and password field and a "Start Climbing" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password combination and press the "Start Climbing" button
    * **Then** at the top of the form, I will see a red message `Invalid inputs :( please try again`.
3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    * **Then** at the top of the form, I will see a red message `Invalid inputs :( please try again`.
4. **When** I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
    * **Then** I will be redirected to my user page at `/users/:id`.

## Nav Bar
As a **logged in user**, I want to **see a Nav Bar** at the top of the page, so I can **navigate between pages and logout**.

### Questions
  * What will the nav bar allow the user to do?
    * Navigate between pages and logout
  * Which pages will there be links to in the nav bar?
    * "My Forest" `/users/:id`, "Find Trees" `/trees/`, and as a stretch goal, "Highest Climber" `/users`
  * How will the links be made?
    * Using anchor tags with an href to the corresponding page.
  * How will the nav bar allow a user to logout?
    * Using an anchor tag with an `href` to `/logout`
  * When a user clicks the logout button, what page will they be redirected to?
    * First to `/logout` and that route handler will redirect them to `/login`
  * How will the nav bar be created?
    * As the layout file in our pug templates and other pug files will extend it.

### Acceptance Criteria
**Given** that I am a **logged-in user**
1. **When** I click logout
    * **Then** I will be redirected via the href on the anchor tag to `/logout` and that route handler will log me out and redirect me to `/login`
2. **When** I click on "My Forest"
    * **Then** I will be redirected via the href on the anchor tag to `/users/:id`
3. **When** I click on "Find trees"
    * **Then** I will be redirected via the href on the anchor tag to `/trees`

## View Trees
As a **logged in user** I want to **view a list of trees** so that **I can find new trees that might interest me.**

### Questions
* How will the trees be displayed on the screen?
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
  * Potentially dependent on mediascreen size, following bootstrap convention for @media screen, 16 per page standard for bull screen seems like a good starting point
* Will there be a search or filter option?
  * Trees will be ordered by `PK` as a default, search and filter will be a stretch goal.
* What route is used to view trees?
  * A `GET` request to `/trees`
* What happens when a user clicks on a specific tree?
  * The user is redirected to the detailed tree view at `/trees/:id`
* What other ways can a user interact with trees on this page?
  * Users can add trees to their forest -- [see Mark tree as "climbed" or "want to climb"](https://github.com/zduvall/GoodTrees/wiki/User-Stories#mark-tree-as-climbed-or-want-to-climb) below

### Acceptance Criteria
**Given** that I am a **logged-in user**
  1. **When** I use the option to view trees
      * **Then** a list of all (or filtered) trees shows up.
  2. **When** I click on a specific tree
      * **Then** I will be redirect to a detailed view of that tree at `/trees/:id`.

## Create Tree
As a **registered user**, I want to **add new trees to the site**, so that I and others can **review them and add them to my forest**.

### Questions
* What fields will be shown on the form?
  * `name`, `location`, and `description` (`addedBy` will be set on the backend to id of user who is logged in)
* What happens when a user enters invalid credentials?
    * Use express middleware to send error to a front end error display text field
* What route is used to add trees?
  * A `POST` request to `/trees`.
* Where will we redirect a user after creating a tree?
  * yes, to the single tree’s resource display or the profile forest page 
* Is this tree in the user’s forest by default?
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
  * Yes!
* What happens if a tree already exists?
  * As a stretch goal: Redirect the user to the single tree’s resource display.

### Acceptance Criteria
**Given** that I am a **logged-in user**
  1. **When** I fill in the add tree form with valid information
      * **Then** the new tree appears listed.
  2. * **When** I add invalid or missing information to the form and attempt to submit
      * **Then** the form validations fail and return me to the form with an error message.

## Mark tree as "climbed" or "want to climb"
As a **logged-in user** I want to be able to click a button so that I an mark a tree as “climbed” or "want to climb"
## Questions
  * How would the page let the user know a tree has been marked as “climbed”?
  XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
    * By changing the text and color dynamically without refreshing entire page(AJAX)
  * How would our app handle updating the database and the user’s climberScore?
    * Changing the BOOLEAN value to true for “Climbed!” and false to “Climbed?”
  * Where will users be able to mark trees?
    * On the discover page
  * Will users be able to toggle how trees in their forest are marked?
    * Yes, the buttons will be available on trees in their forest
    
### Acceptance Criteria
**Given** I am a logged-in user
  1. **When** I click the “climbed” button
      * **Then** the *GoodTrees App* will use AJAX to update the climb status button by changing the color and the text to “climbed!”
  2. **When** I click the “want to climb” button
      * **Then** the **GoodTrees App* will use AJAX to update the climb status by changing the color and the text to “want to climb”

## View own forest
As a logged in user, I want to be able to view my own forest so that I can keep track of which trees I have climbed and want to climb.
## Questions
## Acceptance Criteria

## Review a tree
As a logged in user, I want to be able to review trees so that I and others can see my reviews.

### Questions
* How will a user access the review form for a tree?
  * User will click on a review button which will redirect them to /review/:id
* What is included on the review form for the tree?
  * reviewText, difficulty, funFactor, viewFromTop 
* What type of elements are used for those form items?
  * reviewText: `textarea`
  * difficulty: `select` element with four `option` elements 
    * easy (value=1), medium (value=2), hard (value=3), danger seeker (value=4)
  * funFactor: `select` element with four `option` elements 
    * boring (value=1), okay (value=2), enjoyable (value=3), amazing (value=4)
  * viewFromTop: `select` element with four `option` elements 
    * dull (value=1), good (value=2), great (value=3), mesmerizing (value=4)
* Where should the user be redirected after reviewing?
  * User will be redirected to the detailed view of the tree they reviewed `/trees/:id`

### Acceptance Criteria
1. **Given** that I'm a logged-in user and
   * **When** I'm on the `/review/:id` route
   * **Then** there will be a review form with four fields and a "Submit" button to submit the form.
2. **When** I try to fill out the form with empty inputs and press Enter or press the "Submit" button
   * **Then** at the top of the form, I will see a red message "Review fields cannot be empty"
3. **When** I try to fill out the form with valid inputs and press press Enter or press the "Submit" button
   * **Then** I will be redirected to the detailed view of the tree I reviewed `/trees/:id`

## Climb Status
As a user, I want to know my climb status, so I can be motivated to get out there and climb more trees.
### Questions
### Acceptance Criteria

&nbsp;

# Stretch goals for User Stories

## View all Users (stretch goal, ordered by highest climber)
As a... I want to... so that...
### Questions
### Acceptance Criteria

## Mark a tree as favorite
As a **logged-in-user** I want to be able to **favorite** a tree, so that I can I keep a record of my **favorited trees** that I’ve climbed or want to climb in my personal **forest**.
### Questions
*How would the page let the user know a tree has been “favorited”?
  *It display the favorited tree, in the forest.
*How would the app update the database with the “favorited” trees?
 *We will use sequelize to POST and add favorited tree to database.
*How would the front-end display our “favorited” trees?(maybe stretch goal depending on our implementation of how trees are displayed.)
### Acceptance Criteria
1.**Given** I am a user that’s signed in.
* **When** I click on add **favorite tree** 
* **Then** the new tree appears listed.

# Add future sections here...

