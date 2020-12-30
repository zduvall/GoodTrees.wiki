User-facing routes

## `/login`
Log In Page

**HTML Routes Used**
* GET `/login` -- _show form to login_
* POST `/login` -- _login user_

## `/signup`
Sign Up page

**HTML Routes Used**
* GET `/register` -- _show form to create user_
* POST `/register` -- _create user and login user_

## `/trees/:id`
Authentication required to access

Navigation bar, list trees, details for specified tree, review tree, mark tree (add to forest as climbed or want to climb)
* Stretch: Tree edit form, tree delete button

**HTML Routes Used**
* GET `/trees` -- _show all trees_
* GET `/trees/new` -- _show form to create tree_
* POST `/trees` -- _create tree_
* GET `/trees/:id` -- _show specified tree_
* POST `/forestConnections/new` -- _mark tree, creates a ForestConnection_

**Stretch HTML Route**
* GET `/trees/:id/edit` -- _show form to edit tree_

**Stretch API Routes**
* PUT/PATCH `/api/trees/:id` -- _edit tree_
* DELETE `/api/trees/:id` -- _delete tree _

## `/users/:id`
Authentication required to access

Navigation bar, forest, tree mark button
* Stretch: when viewing own user page, show tree fav/unfav button

**HTML Route Used**
* GET `/user/:id` -- _show user page with their forest_
* GET `/user/:id/logout` -- _logout user and redirect to login page_
* POST `/forestConnections/new` -- _mark tree, creates a ForestConnection_

**API Route**
* PUT/PATCH `/forestConnections` -- _mark a tree in your own forest as a favorite or not_
