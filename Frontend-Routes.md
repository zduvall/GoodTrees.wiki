User-facing routes

## `/login`
Log In Page

**API Routes Used**
* GET /api/login
* POST /api/login

## `/signup`
Sign Up page

**API Routes Used**
* GET /api/register
* POST /api/register

## `/trees/:id`
Authentication required to access

Navigation bar, list trees, details for specified tree, review tree, mark tree (add to forest as climbed or want to climb)
* extra: tree edit form, tree delete button

**API Routes Used**
* GET /api/trees -- show all trees
* GET /api/trees/new -- show form to create tree
* POST /api/trees -- create tree
* GET /api/trees/:id -- show specified tree

**Stretch API Routes**
* GET /api/trees/:id/edit -- show form to edit tree
* POST /api/trees/:id -- edit tree
* POST /api/trees/:id/delete -- delete tree 

## `/users/:id`
Authentication required to access

Navigation bar, forest

If viewing own user profile: tree mark button, tree fav/unfav button

**API Routes Used**
* GET /api/user/:id
