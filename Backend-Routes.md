## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `user`
- `POST /api/user` - creates a new user
- `PATCH /api/users/:id` - updates an existing user's details

### `session`
- `GET /api/session` - restore session
- `POST /api/session` - user's session login
- `DELETE /api/session` - user's session logout 

### `businesses`
- `GET /api/businesses` - gets all businesses
- `GET /api/businesses/:id` - gets specified business via id

### `reviews`
- `GET /api/reviews` - gets all reviews
- `GET /api/reviews/:id` - gets specified review via id
- `POST /api/reviews` - creates new review
- `PATCH /api/reviews/:id` - updates review
- `DELETE /api/reviews/:id` - deletes review