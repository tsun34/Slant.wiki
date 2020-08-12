## Users

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`email`| string | not null, indexed, unique | 
|`full_name`| string | not null | 
|`display_name` | string | allow null |
|`title` | string | allow null|
|`avatar`| string | allow null | 
|`description` | text | allow null |
|`status` | integer* | not null | 
|`password_digest` | string | not null |
|`session_token` | string | not null, indexed, unique| 
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|

\* status: {0: offline, 1: online, 2: away, 3: invisible}

* `user` has_many `message`, has_many `channel` through `subscription`, has_many `conversation` through `membership`, has_many `adminship`

## Messages

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`body`| text | not null |
|`author_id`| integer |not null, foreign key*|
|`receiver_type`| string** | not null|
|`receiver_id`|integer|not null, foreign key***|
|`parent_id`****|integer|allow null|
|`timestamp`| datetime |not null|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|

\* `author_id` is a foreign key belonging to the `Users` table

\** `receiver_type` : ['channel', 'direct', 'group']

\*** `receiver_id` is a foreign key. Depending on the `receiver_type` it could belong to either the `Channels`, the `Users` or the `Conversations` table 

\**** `parent_id` refers to the primary key of its parent message if this message is a part of a thread

* `message` belongs_to `user`

## Channels 

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`name`|string|not null, indexed, unique|
|`description`|string | allow null|
|`admin_id`|integer|not null, foreign key*|
|`is_private`|boolean| not null|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|

\*`admin_id` is a foreign key belonging to the `Users` table

* `channel` has_many `subscriber` through `subscription`
* `channel` belongs_to `admin`

## Subscription 

* (join table describing polymorphic association between users and channels)

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`user_id`|integer|not null, indexed|
|`channel_id`|integer|not null, indexed| 
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|

## Conversations (Group DMs) 

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|

* `conversation` has_many `member` through `membership`

## Membership

* (join table describing polymorphic association between users and conversations(group DMs))

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`user_id`|integer|not null, indexed|
|`conversation_id`|integer|not null, indexed| 
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|

