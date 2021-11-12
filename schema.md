# Postgres Database Schema

## users
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|profile_picture|||
|header_picture|||
|created_at|datetime|not null|
|updated_at|datetime|not null|

## posts
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|description|text||
|created_at|datetime|not null|
|updated_at|datetime|not null|

## pictures
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|post_id|integer|not null, indexed, unique|
|picture|||
|created_at|datetime|not null|
|updated_at|datetime|not null|

## likes
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|liker_id|integer|not null, foreign key|
|post_id|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## comments
|`column name`|`data type`|`details`|
|-|-|-|
|id|integer|not null, primary key|
|commenter_id|integer|not null, foreign key|
|body|text|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

***

**bonus**