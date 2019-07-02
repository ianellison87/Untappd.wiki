# Backend routes
---
## HTML
---
* GET / StaticPagesController#root
## API Endpoints
---
## users
* GET /api/users - returns the user information of displayed reviews and ratings
* POST /api/users - sign up
---
## session
* POST /api/session - log in
* DELETE /api/session - log out
---
## Reviews
* GET /api/reviews - returns relevant reviews (filtered by data/params)
* POST /api/reviews - creates a reviews
* PATCH /api/reviews/:id - edit a reviews
---
## Beers

* GET /api/reviews
* POST /api/reviews/beers - rates a beer
* DELETE /api/:review_id/beers - removes a rating
