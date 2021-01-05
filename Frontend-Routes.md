User-facing routes
* [`/users/login`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#login)
* [`/users//logout`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#logout)
* [`/users//signup`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#signup)
* [`/trees/:id`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#treesid)
* [`/users/:id`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#usersid)
* [`/reviews`](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#reviews)
* [Corresponding `.pug` files](https://github.com/zduvall/GoodTrees/wiki/Frontend-Routes#pug-files)

## `/users/login`
Login Page

**Routes Used**
* GET `/users/login` -- _show form to login_
* POST `/users/login` -- _login user_

## `/users/logout`
Logout button in navbar, authentication required to access

**Route Used**
* GET `/users/logout` -- _logout user_

## `/users/signup`
Sign Up page

**Routes Used**
* GET `/users/sign-up` -- _show form to create user_
* POST `/users/sign-up` -- _create user and login user_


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
* GET `/users` -- _list all users without details (just userName and climber score), default ordered by PK_
* GET `/users/:id` -- _show user page with their climber score and forest (all trees marked as "climbed" or "want to climb")_

See [API Documentation](https://github.com/zduvall/GoodTrees/wiki/API-Documentation) for details on toggling between "climbed" and "want to climb"

**Stretch Route**
* GET `/users/:id/reviews` -- _show all reviews a user has written_

## `/reviews`
Authentication required to access

Navigation bar, form to review a tree

**Routes Used**
* GET `/reviews/new` -- _show review form_
* POST `/reviews` -- _create review_

## `.pug` files

* `layout.pug` for nav bar (all pages extend this)
* `utils.pug` for:
  * `tree` mixin for undetailed view of a tree
  * `validationErrorSummary` mixin for displaying errors
  * `field` mixin for creating fields in our forms
* Trees
  * `all-trees.pug` to view list of all trees (use tree mixin) -- `GET` `/trees`
  * `tree.pug` to view details of a specific tree -- `GET` `/trees/:id`
  * `create-tree.pug` to view form to create a new tree (use validationErrorSummary mixin and field mixin) -- `GET` `/trees/new`
  * `review-tree.pug` to view form for creating a review (use validationErrorSummary mixin and field mixin) -- `GET` `/reviews/new`
* Users
  * `user.pug` to view user’s forest and climber score (use tree mixin) -- `GET` `/users/:id`
  * `login.pug` to view form to login (use validationErrorSummary mixin and field mixin) -- `GET` `/login`
  * `sign-up.pug` to view form to register/create a user (use validationErrorSummary mixin and field mixin) -- `GET` `/signup`
  * `highest-climber.pug` (stretch goal) to view all users ranked by climber score -- `GET` `/users`

