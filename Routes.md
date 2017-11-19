API Endpoints
------
### `users`
* `POST /api/users` `users#create` - Sign Up

### `session`
* `POST /api/session` `session#create` - Log In
* `DELETE /api/session` `session#destroy` - Log Out

### `boards`
* `GET /api/boards` `boards#index` - Returns all boards, including shared boards
* `GET /api/boards/:id` `boards#show` - Returns single board
* `POST /api/boards` `boards#create` - Create board
* `PATCH /api/boards/:id` `boards#edit` - Rename board
* `DELETE /api/boards/:id` `boards#destroy` - Delete board

### `lists`
* `GET /api/boards/:boardid/lists` `lists#index` - Returns all lists for a board
* `POST /api/lists` `lists#create` - Create new list
* `PATCH /api/lists/:id` `lists#edit` - Rename a list
* `DELETE /api/lists/:id` `lists#destroy` - Destroy a list

### `cards`
* `GET /api/boards/:boardid/:listid/cards` `cards#index` - Returns all cards for a specific list for a specific board
* `GET /api/cards/:id` `cards#show` - Returns a specific card
* `POST /api/cards/` `cards#create` - Create a card
* `PATCH /api/cards/:id` `cards#edit` - Edit a card
* `DELETE /api/cards/:id` `cards#destroy` - Delete a card

### `comments`
* `GET /api/boards/:boardid/:listid/:cardid/comments` `comments#index` - Returns all comments for a specific card
* `POST /api/comments/` `comments#create` - Add a comment
* `PATCH /api/comments/:id` `comments#edit` - Edit a comment
* `DELETE /api/comments/:id` `comments#destroy` - Delete a comment

### `board_shares`
* `POST /api/:boardid/board_shares` `board_shares#create` - Share a board
* `DELETE /api/:boardid/:id` `board_shares#destroy` - Remove user from board

Frontend Routes
------
* `/#/login` - Log In
* `/#/signup` - Sign Up
* `/#/boards` - Boards Index
* `/#/boards/:boardid` - Board Show
* `/#/cards/:cardid` - Card Detail Show