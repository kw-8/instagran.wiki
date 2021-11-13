# Postgres Database Schema

## users
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|profile_picture_id|integer|foreign key|
|header_picture_id|integer|foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on username, `unique: true`
* index on session_token, `unique: true`
* profile_picture_id and header_picture_id reference `pictures`

## posts
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|poster_id|integer|not null, foreign key|
|description|text||
|created_at|datetime|not null|
|updated_at|datetime|not null|
* poster_id references `users`

## pictures
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|post_id|integer|not null, indexed, unique|
|picture_url|text|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* post_id references `posts`
* picture_url references aws link

## likes
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|liker_id|integer|not null, foreign key|
|post_id|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* liker_id references `users`
* post_id references `posts`

## comments
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|commenter_id|integer|not null, foreign key|
|body|text|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* commenter_id references `users`

***

**bonus**