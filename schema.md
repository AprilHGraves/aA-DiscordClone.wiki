# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null                  |
| `tag`             | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `tag`, unique: true
+ index on `email`, unique: true
+ index on `session_token`, unique: true
+ has_many :server_memberships
+ has_many :servers through :server_memberships

## `servers`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `owner_id`        | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `owner_id`
+ belongs_to :owner
+ has_many :server_memberships
+ has_many :users through :server_memberships
+ has_many :channels
+ has_many :messages through :channels
+ has_many :roles

## `server_memberships`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed         |
| `nickname`        | string    |                           |
| `server_id`       | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on [`user_id`,`server_id`], unique: true
+ index on `server_id`
+ belongs_to :user 
+ belongs_to :server

## `server_invites`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `code`            | string    | not null, indexed, unique |
| `uses`            | integer   | not null                  |
| `max_uses`        | integer   |                           |
| `expire_date`     | datetime  |                           |
| `inviter_id`      | integer   | not null, indexed         |
| `server_id`       | integer   | not null, indexed         |
| `channel_id`      | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `server_id`
+ index on `channel_id`
+ index on `code`, unique: true

## `channels`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `topic`           | text      |                           |
| `server_id`       | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `server_id`
+ belongs_to :server
+ has_many :messages

## `channel_permissions`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `channel_id`      | integer   | not null, indexed         |
| `read`            | boolean   | not null                  |
| `send`            | boolean   | not null                  |
| `permissible_id`  | integer   | not null                  |
| `permissible_type`| string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on [`channel_id`, `permissible_type`, `permissible_id`]
+ belongs_to :channel

## `roles`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `color`           | string    | not null                  |
| `order`           | integer   | not null                  |
| `admin`           | boolean   | not null                  |
| `server_id`       | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `server_id`
+ index on [`order`,`server_id`], unique: true
+ belongs_to :server
+ has_many :role_assignments
+ has_many :users through :role_assignments

## `role_assignments`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed         |
| `role_id`         | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `role_id`
+ index on [`user_id`,`role_id`], unique: true
+ belongs_to :user 
+ belongs_to :role 

## `dm_conversations`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ has_many :messages

## `dm_memberships`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed         |
| `dm_id`           | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `user_id`
+ index on `dm_id`
+ index on [`user_id`,`dm_id`], unique: true
+ belongs_to :user
+ belongs_to :dm_conversation

## `messages`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed         |
| `body`            | text      | not null                  |
| `messagable_id`   | integer   | not null                  |
| `messagable_type` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |



