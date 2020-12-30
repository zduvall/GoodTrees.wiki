User-facing routes

## `/login`
Log In Page

**API Routes Used**
* GET `/login`
* POST `/login`

## `/signup`
Sign Up page

**API Routes Used**
* GET `/register`
* POST `/register`

## `/trees/:id`
Authentication required to access

Navigation bar, list trees, details for specified tree, review tree, mark tree (add to forest as climbed or want to climb)
* Stretch: Tree edit form, tree delete button

**API Routes Used**
* GET `/trees` -- show all trees
* GET `/trees/new` -- show form to create tree
* POST `/trees` -- create tree
* GET `/trees/:id` -- show specified tree

**Stretch API Routes**
* GET `/trees/:id/edit` -- show form to edit tree
* POST `/trees/:id` -- edit tree
* POST `/trees/:id/delete` -- delete tree 

## `/users/:id`
Authentication required to access

Navigation bar, forest

If viewing own user profile: tree mark button, tree fav/unfav button

**API Routes Used**
* GET `/user/:id`
