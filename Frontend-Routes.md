User-facing routes

## `/login`
Log In Page

**HTML Routes Used**
* GET `/login`
* POST `/login`

## `/signup`
Sign Up page

**HTML Routes Used**
* GET `/register`
* POST `/register`

## `/trees/:id`
Authentication required to access

Navigation bar, list trees, details for specified tree, review tree, mark tree (add to forest as climbed or want to climb)
* Stretch: Tree edit form, tree delete button

**HTML Routes Used**
* GET `/trees` -- show all trees
* GET `/trees/new` -- show form to create tree
* POST `/trees` -- create tree
* GET `/trees/:id` -- show specified tree

**Stretch HTML Route**
* GET `/trees/:id/edit` -- show form to edit tree

**Stretch API Routes**
* PUT/PATCH `/api/trees/:id` -- edit tree
* DELETE `/api/trees/:id/delete` -- delete tree 

## `/users/:id`
Authentication required to access

Navigation bar, forest

If viewing own user profile: tree mark button, tree fav/unfav button

**HTML Route Used**
* GET `/user/:id`

**API Route Used**
* PUT/PATCH '/api/forestConnections/:id
