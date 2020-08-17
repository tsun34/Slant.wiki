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

* `user` has_many `message`, has_many `direct_message` through `membership`, has_many `conversation` through `subscription`, has_many `adminship`

## Messages

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`body`| text | not null |
|`author_id`| integer |not null, foreign key*|
|`parent_id`**|integer|allow null|
|`timestamp`| datetime |not null|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|

\* `author_id` is a foreign key belonging to the `Users` table

\** `parent_id` refers to the primary key of its parent message if this message is a part of a thread

* `message` belongs_to `user`

## Conversation (Channel or Group)

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`name`|string|not null, indexed, unique|
|`description`|string | allow null|
|`admin_id`|integer| not null, foreign key*|
|`is_private`|boolean| not null|
|`conversation_type`**|string| not null|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|

\*`admin_id` is a foreign key belonging to the `Users` table

\** `conversation_type` can be either `channel` or `group`. Different UI will be displayed base on the type.

* `conversation` has_many `subscriber` through `subscription`
* `conversation` belongs_to `admin`

## Direct_Message (DMs) 

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|


## Subscription 

* (join table between messages and conversations/DMs)

|Column Name | Data Type | Details |
|-------|-------|-------|
|`id`|integer| not null, primary key|
|`message_id`|integer|not null, indexed|
|`receiver_type`|string|not null|
|`receiver_id`|integer|not null, indexed| 
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|

\* `receiver_type` can be either `conversation` or `direct_message`
\** `receiver_id`, a foreign key, is either `conversation_id` or `direct_message_id` depending on the `receiver_type`.