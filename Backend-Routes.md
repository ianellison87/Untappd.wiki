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
* GET /api/reviews/:id - returns reviews
* POST /api/reviews - creates a reviews
* PATCH /api/reviews/:id - edit a reviews
* DELETE /api/reviews/:id - remove a reviews
---
## Beers
* POST /api/chirps/reviews/beers - rates a beer
* DELETE /api/chirps/:review_id/beers - removes a rating
