![alt text](https://github.com/wfragoso02/NextUp/blob/master/app/assets/images/7eafeab6-7e83-4b28-844e-ec51cb2c46b9.png)
# Schema
---

## `Users`

| Column name  | Data type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, indexed  |
| email  | string | not null, indexed, unique  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

1. Associations 
* has many `profiles`
2. Index
* on `session_token` (unique true)
* on `email` (unique true)

## `Profiles`
| Column name  | Data type | Details |
| ------------- | ------------- | ------------- |
| id | integer | not null, indexed |
| name | string | not null |
| image_url | text | not null |
| user_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
1. Associations
* belongs to a `user`
* has one `list`
* has many `list_items`
2. Indexed
* on `id` (unique true)
* on `user_id` (foreign key)

## `Videos`
| Column name  | Data type | Details |
| ------------- | ------------- | ------------- |
| id | integer | not null, indexed, unique |
| title | string | not null |
| description | text | not null |
| rating | string | not null |
| genre_ids | string | not null, indexed, foreign key |
| cast | string | (optional) |
| creator | string | (optional) |
| created_at | datetime | not null |
| updated_at | datetime | not null |
1. Associations
* has many `genres`
2. Indexed
* on `id` (unique true)
* on `genre_ids` (foreign key)

## `Genre`
| Column name  | Data type | Details |
| ------------- | ------------- | ------------- |
| id | integer | not null, indexed, unique |
| name | string | not null |
| video_ids | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
1. Associations
* has many `videos`
2. Indexed
* on `id` (unique true)

## `Lists`
| Column name  | Data type | Details |
| ------------- | ------------- | ------------- |
| id | integer | not null, indexed |
| profile_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
1. Associations 
* belongs to a `profile`
* has many `list_items`
2. Index
* on `id` (unique true)
* on `profile_id` (foreign key)

## `Lists-items`
| Column name  | Data type | Details |
| ------------- | ------------- | ------------- |
| id | integer | not null, indexed |
| list_id | integer | not null, indexed, foreign key |
| profile_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
1. Associations 
* belongs to a `profile`
* belongs to a `list`
2. Index
* on `id` (unique true)
* on `profile_id` (foreign key)
* on `list_id` (foreign key)



---

> ### `Ideas`

> 1. A joins table for `Genres` and `Videos`
> * change the `video_ids` on my `Genres` table to my joins table and vise versa for my `Video`s table with `genre_ids`