User-facing routes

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
* GET `/trees` -- _show all trees without details (just name), default ordered by PK (essentially our home page)_
* GET `/trees/new` -- _show form to create tree_
* POST `/trees` -- _create tree_
* GET `/trees/:id` -- _show specified tree with details (description, location, avg ratings, reviews...)_

**API Routes Used**
* POST `/api/forestConnection` -- _mark tree as "climbed" or "want to climb", creates a ForestConnection between logged in user (userId) and tree they chose (treeId)_
* PUT/PATCH `/api/forestConnection` -- _update ForestConnection_

**Stretch Route**
* GET `/trees/:id/edit` -- _show form to edit tree_

## `/users/:id`
Authentication required to access

Navigation bar, forest with list of trees

**Routes Used**
* GET `/users` -- _show all users_
* GET `/users/:id` -- _show user page with their forest_

**API Routes Used**
* PUT/PATCH `/api/forestConnection/:id` -- _update ForestConnection to toggle between "climbed" or "want to climb"_
* DELETE `/api/forestConnection/:id` -- _delete ForestConnection, removes tree from forest completely_

**Stretch API Route Used**
* POST `/api/forestConnection/' when viewing own user page, show tree fav/unfav button next to trees in forest

## `/reviews/:id`
Authentication required to access

Navigation bar, form to review a tree

**Routes Used**
* GET `/reviews/:id` -- _show review form_
* POST `/reviews/:id` -- _create review_

