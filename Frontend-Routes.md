User-facing routes

## /login
Log In Page

API Routes Used
POST /api/session

## /signup
Sign Up page

API Routes Used
POST /api/users

## /home
Authentication required to access

Navigation bar, list of chirps, chirp creation form, chirp edit form, chirp delete button, chirp like/unlike button

API Routes Used
GET /api/chirps
POST /api/chirps
POST /api/chirps/:id/likes
DELETE /api/chirps/:id/likes
PUT /api/chirps/:id
DELETE /api/chirps/:id

## /chirps/:id
Authentication required to access

Navigation bar, details for specified chirp, chirp edit form, chirp delete button, chirp like/unlike button

API Routes Used
GET /api/chirps
POST /api/chirps/:id/likes
DELETE /api/chirps/:id/likes
PUT /api/chirps/:id
DELETE /api/chirps/:id