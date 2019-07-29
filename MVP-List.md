
# MVP List

Loose is a clone of the chat app, [Slack](https://slack.com/) (wait, really?) It allows users to chat with one another within channels (which are themselves within a workspace). It's primarily used by professionals to communicate with their teams.



## 1. Hosting on Heroku -- 7/30/2019 (0.5 days)
   * Host it on Heroku.

## 2. Auth/login, user creation, and auth/protected routes -- 7/30/2019 - 8/1/2019 (1.5 days)
   * Users can create accounts and log in
   * Logged in users see a lists of channels
   * Users can only view channels for which they have permissions

## 3. Messages / live chat 8/1/2019 -- 8/3/2019 (3 days)
   * Logged in users can send messages to channels they belong to
   * Logged in users can see a list of messages for channels they belong to
   * Users can send messages in realtime (using websockets)
   * Users can DM other users/groups of users

## 4. Channels  -- 8/4/2019 (1 day)
   * Users can add themselves to pre-existing channels
   * Users with mod permissions for a workspace can create channels
   * Users with mod/admin workspace permissions can add other users to channels (bonus?)

## 5. Permissions -- 8/5/2019 (1 day)
   * Workspace admins can assign workspace permissions to other users
   * Channel mods can assign channel permissions to other users

## 6. Workspaces -- 8/6/2019 (1 day) (BONUS)
   * Any logged in user can create new workspaces

## 7. Production ReadMe -- 8/7/2019 (0.5 days)