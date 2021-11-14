# Postgres Database Schema

## `users`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`profile_picture_url`|text|not null|
|`header_picture_url`|text|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on username, `unique: true`

## `posts`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`poster_id`|integer|not null, foreign key, indexed|
|`description`|text||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* poster_id references `users`

## `pictures`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`post_id`|integer|not null|
|`picture_url`|text|not null, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* post_id references `posts`; it's not unique because a post may have more than one picture
* picture_url references aws link

## `likes`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`liker_id`|integer|not null, foreign key, indexed|
|`post_id`|integer|not null, foreign key, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* liker_id references `users`
* post_id references `posts`
* indexed on `[:chirp_id, :user_id], unique: true`

## `comments`
|column name|data type|details|
|-|-|-|
|`id`|integer|not null, primary key|
|`post_id`|integer|not null, foreign key, indexed|
|`commenter_id`|integer|not null, foreign key, indexed|
|`body`|text|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* post references `posts`
* commenter_id references `users`

***

**bonus**