# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - get a user's username, tag, email
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit user info
* `DELETE /api/users/:id` - delete account
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `servers`
* `GET /api/users/:user_id/servers` - get a user's servers
* `GET /api/server/:id` - get a server
* `POST /api/servers` - create a server
* `PATCH /api/servers/:id` - edit a server
* `DELETE /api/servers/:id` - delete a server
### `server_memberships`
* `POST /api/server_memberships` - join a server
* `PATCH /api/server_memberships/:id` - change nickname
* `DELETE /api/server_memberships/:id` - leave a server
### `channels`
* `GET /api/servers/server_id/channels` - get a server's channels
* `GET /api/channels/:id` - get a channel
* `POST /api/channels` - create a channel
* `PATCH /api/channels/:id` - edit a channel
* `DELETE /api/channels/:id` - delete a channel
### `channel_permissions`
* `POST /api/channel_permissions` - create permission
* `PATCH /api/channel_permissions/:id` - edit permission
* `DELETE /api/channel_permissions/:id` - delete permission
### `roles`
* `GET /api/servers/:server_id/roles` - get a server's roles
* `POST /api/roles` - create role
* `PATCH /api/roles/:id` - edit role
* `DELETE /api/roles/:id` - delete role
### `role_assignments`
* `POST /api/role_assignments` - create assignment
* `DELETE /api/role_assignments` - delete assignment
### `dm_conversations`
* `GET /api/dm_conversations/:id` - get a dm_conversation
* `POST /api/dm_conversations` - create dm conversation
### `dm_memberships`
* `POST /api/dm_memberships` - join dm conversation
### `messages`
* `GET /api/channels/:channel_id/messages` - get a channel's messages
* `GET /api/dm_conversations/:dm_conversation_id/messages` - get a dm's messages
* `POST /api/messages` - create message
* `PATCH /api/messages/:id` - edit message
* `DELETE /api/messages/:id` - delete message