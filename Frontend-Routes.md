User-facing routes
* [`/login`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#login)
* [`/logout`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#logout)
* [`/signup`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#signup)
* [`/trees/:id`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#treesid)
* [`/users/:id`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#usersid)
* [`/reviews`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#reviews)

## `/login`
Login Page

**Routes Used**
* GET `/login` -- _show form to login_
* POST `/login` -- _login user_

## `/logout`
Logout button in navbar, authentication required to access

**Route Used**
* GET `/logout` -- _logout user_

## `/signup`
Sign Up page

**Routes Used**
* GET `/signup` -- _show form to create user_
* POST `/signup` -- _create user and login user_


## `/trees/:id`
Authentication required to access

Navigation bar, list trees, details for specified tree, review tree, mark tree (add to forest as climbed or want to climb)
* Stretch: Tree edit form, tree delete button

**Routes Used**
* GET `/trees` -- _list all trees without details (just name and avg scores), default ordered by PK (essentially our home page)_
* GET `/trees/new` -- _show form to create tree_
* POST `/trees` -- _create tree_
* GET `/trees/:id` -- _show specified tree with details (description, location, avg ratings, corresponding reviews...)_

**Stretch Route**
* GET `/trees/:id/edit` -- _show form to edit tree_

See [API Documentation](https://github.com/zduvall/GoodTrees/wiki/API-Documentation) for details on marking trees as "climbed" or "want to climb"

## `/users/:id`
Authentication required to access

Navigation bar, forest with list of trees

**Routes Used**
* GET `/users` -- _list all users without details (just userName and climber score), default ordered by PK _
* GET `/users/:id` -- _show user page with their climber score and forest (all trees marked as "climbed" or "want to climb")_

See [API Documentation](https://github.com/zduvall/GoodTrees/wiki/API-Documentation) for details on toggling between "climbed" and "want to climb"

**Stretch API Route Used**
* POST `/api/forestConnection/' when viewing own user page, show tree fav/unfav button next to trees in forest

## `/reviews`
Authentication required to access

Navigation bar, form to review a tree

**Routes Used**
* GET `/reviews` -- _show review form_
* POST `/reviews` -- _create review_

