User-facing routes

## /login
Log In Page

**API Routes Used**
* POST /api/login

## /signup
Sign Up page

**API Routes Used**
* POST /api/register

## /home
Authentication required to access

Navigation bar, trees, tree creation form, tree review and mark buttons (extra: tree edit form, tree delete button)

**API Routes Used**
* GET /api/trees
* POST /api/trees/create
* POST /api/trees/:treeId/mark

## /user
Authentication required to access

Navigation bar, forest

If viewing own user profile: tree mark button, tree fav/unfav button

**API Routes Used**
* GET /api/user
* POST /api/user/:forestId/fav