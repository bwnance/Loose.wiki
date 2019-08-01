### Users

| Column Name     | Data     | Details                   |
|-----------------|----------|---------------------------|
| id              | integer  | primary key, not null     |
| username        | string   | indexed, unique, not null |
| email           | string   | indexed, unique, not null |
| password_digest | string   | not null, not null        |
| session_token   | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

* password_digest is BCrypt hashed+salted password
* User belongs to many workspaces/channels
* User has many ChannelPermissions
* User has many WorkspacePermissions

### Messages

| Column Name       | Data    | Details               |
|-------------------|---------|-----------------------|
| id                | integer | primary key, not null |
| sender_id         | integer | indexed, not null     |
| messageable_id        | integer | indexed, not null     |
| messageable_type      | string  | not null              |
| parent_message_id | integer | indexed               |
| body              | text    | not null              |
| created_at        | datetime| not null              |
| updated_at        | datetime| not null              |

* sender_id is user sending the message
* parent_message_id is parent message (for threads)
* Message belongs to single channel or DM
* channel_type is either 'DM' or 'CHANNEL'

### Channels

| Column Name  | Data    | Details               |
|--------------|---------|-----------------------|
| id           | integer | primary key, not null |
| title        | string  | not null              |
| workspace_id | integer | not null, indexed     |
| created_at   | datetime| not null              |
| updated_at   | datetime| not null              |
 
* Channels belong to a single workspace

### DM

| Column Name  | Data    | Details               |
|--------------|---------|-----------------------|
| id           | integer | primary key, not null |
| title        | string  | not null              |
| workspace_id | integer | not null, indexed     |
| created_at   | datetime| not null              |
| updated_at   | datetime| not null              |
 
* DMs belong to a single workspace

### Workspaces
| Column Name  | Data    | Details               |
|--------------|---------|-----------------------|
| id           | integer | primary key, not null |
| title        | string  | not null              |
| created_at   | datetime| not null              |
| updated_at   | datetime| not null              |

* Workspaces have many channels and users.

### ChannelPermissions
| Column Name      | Data    | Details               |
|------------------|---------|-----------------------|
| id               | integer | primary key, not null |
| user_id          | integer | indexed, not null     |
| channel_id       | integer | indexed, not null     |
| permission_level | string  | indexed, not null     |
| created_at       | datetime| not null              |
| updated_at       | datetime| not null              |

* permission_level is a string -- USER or MOD
* if no permission exists for a user and a channel, channel doesn't show up for the user

### WorkspacePermissions

| Column Name      | Data    | Details               |
|------------------|---------|-----------------------|
| id               | integer | primary key, not null |
| user_id          | integer | indexed, not null     |
| workspace_id     | integer | indexed, not null     |
| permission_level | string  | indexed, not null     |
| created_at      | datetime | not null              |
| updated_at      | datetime | not null              |

* permission_level is a string, USER, MOD, or ADMIN, a lack of a permission for a workspace means a user doesn't belong

### ChannelMemberships

| Column Name | Data    | Details               |
|-------------|---------|-----------------------|
| id          | integer | primary key, not null |
| user_id     | integer | indexed, not null     |
| channel_id  | integer | indexed, not null     |
| created_at  | datetime| not null              |
| updated_at  | datetime| not null              |

### DMMemberships

| Column Name | Data    | Details               |
|-------------|---------|-----------------------|
| id          | integer | primary key, not null |
| user_id     | integer | indexed, not null     |
| dm_id       | integer | indexed, not null     |
| created_at  | datetime| not null              |
| updated_at  | datetime| not null              |


### WorkspaceMemberships

| Column Name  | Data    | Details               |
|--------------|---------|-----------------------|
| id           | integer | primary key, not null |
| user_id      | integer | indexed, not null     |
| workspace_id | integer | indexed, not null     |
| created_at   | datetime| not null              |
| updated_at   | datetime| not null              |

