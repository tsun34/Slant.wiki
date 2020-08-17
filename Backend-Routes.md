## HTML

* `GET` `/StaticPagesController#root`

## API Endpoints (Backend)

### `session`

* `POST` `/api/session` : login `SessionsController#create`
* `DELETE` `/api/session` : logout `SessionsController#destroy`

### `users`

* `GET` `api/users` : return all users `UsersController#index`
* `POST` `api/users` : sign up new users `UsersController#create`
* `PATCH` `api/users/:current_user_id` : edit current user's info `UsersController#update`
* `DELETE` `api/users/:current_user_id` : delete current user `UsersController#destroy`

## `messages`
* `POST` `api/messages` : create a new message `MessagesController#create`
* `PATCH` `api/messages/:message_id` : edit a message `MessagesController#update`

## `conversations`

* `GET` `api/conversations` : return all conversations `ConversationsController#index`
* `GET` `api/conversations/:conversation_id` : return a specific conversation `ConversationsController#show`
* `POST` `api/conversations` : create a new conversation `ConversationsController#create`
* `DELETE` `api/conversations/:conversation_id` : delete the conversation `ConversationsController#destroy`

