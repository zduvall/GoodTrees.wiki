User-facing routes

## `/login`
Login Page

**Routes Used**
* GET `/login` -- _show form to login_
* POST `/login` -- _login user_

## `/logout`
Logout Page

**Route Used**
* GET `/logout` -- _logout user_

## `/signup`
Sign Up page

**Routes Used**
* GET `/register` -- _show form to create user_
* POST `/register` -- _create user and login user_

## `/trees/:id`
Authentication required to access

Navigation bar, list trees, details for specified tree, review tree, mark tree (add to forest as climbed or want to climb)
* Stretch: Tree edit form, tree delete button

**Routes Used**
* GET `/trees` -- _show all trees_
* GET `/trees/new` -- _show form to create tree_
* POST `/trees` -- _create tree_
* GET `/trees/:id` -- _show specified tree_
* POST `/api/forestConnection` -- _mark tree, creates a ForestConnection_
* PUT/PATCH `/api/forestConnection` -- _update ForestConnection_

**Stretch Route**
* GET `/trees/:id/edit` -- _show form to edit tree_

## `/users/:id`
Authentication required to access

Navigation bar, forest, tree mark button
* Stretch: when viewing own user page, show tree fav/unfav button

**Routes Used**
* GET `/users` -- _show all users_
* GET `/users/:id` -- _show user page with their forest_
* POST `/api/forestConnection` -- _mark tree, creates a ForestConnection_
* PUT/PATCH `/api/forestConnection` -- _update ForestConnection_

## `/reviews/:id`
Authentication required to access

Navigation bar, form to review a tree

**Routes Used**
* GET `/reviews/:id` -- _show review form_
* POST `/reviews/:id` -- _create review_

