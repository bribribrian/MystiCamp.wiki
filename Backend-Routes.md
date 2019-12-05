# Backend Routes
## HTML
- GET / StaticPagesController#root 
## API Endpoints
## users
- POST /api/users - sign up
## session
- POST /api/session - log in
- DELETE /api/session - log out
## listings
- GET /api/listings - returns relevant listings
- GET /api/listings/:id - returns listing
- POST /api/listings - may not need
- PATCH /api/listings/:id - may not need
- DELETE /api/listings/:id - may not need
## bookings
- POST /api/bookings - create a booking
- GET /api/bookings - returns a booking
- DELETE /api/bookings/:id - removes a booking
- PATCH /api/bookings/:id - updates a booking
## reviews
- POST /api/reviews/ - create a review
- GET /api/reviews/:id - returns a review
- PATCH /api/reviews/:id/edit - update a review
- DELETE /api/reviews/:id - remove a review

Note: likes does not include a GET route because we will have these routes render the - -api/chirps/show.json.jbuilder view. See Sample State.