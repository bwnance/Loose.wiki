# Backend Routes

### HTML
* `GET / StaticPagesController#root`

## API ENDPOINTS

### Users
* `GET /api/users` - returns user info, for messages and finding users
### session
* `POST /api/session` - login
* `DELETE /api/session` - logout

### Messages
* `GET /api/channels/:channel_id/messages` - get all messages for a channel
* `POST /api/channels/:channel_id/messages/` - create message in channel
* `PATCH /api/messages/:message_id` - edit message

### Channels
* `GET /api/workspaces/:workspace_id/channels` - get all channels in a workspace
* `POST /api/workspaces/:workspace_id/channels` - make new channel in a workspace
* `PATCH /api/channels/:channel_id` edit a channel
* `DELETE /api/channels/:channel_id` - delete a channel

### Workspaces
* `GET /api/workspaces/:workspace_id` - get workspace by id
* `POST /api/workspaces/:workspace_id` - create workspace
* `PATCH /api/workspaces/:workspace_id` - edit workspace
* `DELETE /api/workspaces/:workspace_id` - delete workspace



TBD:
backend routes for permissions?