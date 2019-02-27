# HTML
GET / Single HTML page for the React container

# API Endpoints
## Users
`POST /api/users` - Create a new User

`POST /api/session` - Log in an existing user

`DELETE /api/session` - Log out an existing user

## Businesses
`GET /api/businesses` - Get all businesses, used for search/filter

`GET /api/businesses/:id` - Show Business info such as reviews, ratings, etc.

`POST /api/businesses` - Create a new business

## Reviews
`POST /api/reviews` - Create a review for an existing business

`PATCH /api/review/:id` - Edit existing review from Business Page

`DELETE /api/review/:id` - Remove an existing review from Business Page