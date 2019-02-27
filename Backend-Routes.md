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
`POST /api/business/:business_id/review` - Create a review for an existing business

`PATCH /api/business/:business_id/review/:id` - Edit existing review from Business Page

`DELETE /api/business/:business_id/review/:id` - Remove an existing review from Business Page