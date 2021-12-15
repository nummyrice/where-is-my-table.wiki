<p align="center">
  <a href="https://dbdiagram.io/d/61b7ead58c901501c0eec4c0" target="_blank">
<img src="https://user-images.githubusercontent.com/85666663/145945224-8c38ce40-2450-4b12-a1b7-2afcbcb471f8.png"
  alt="Database Scheme"/></a>
  <br>
  <em>(Click on image for link to dbdiagram.io) </em>
</p>

***


## BELOW IS FOR REFERENCE AND WILL BE REPLACED WHEN I GENERATE DATABASE IN PSQL
### Users

| column name     | data type | details          |
|-----------------|-----------|------------------|
| id              | integer   | not null, pk     |
| first_name      | varchar  | not null |
| email           | varchar   | not null, unique |
| hashed_password | bytea     | not null         |
| profile_image   | varchar   |                  |
| created_at      | timestamp | not null         |
| updated_at      | timestamp | not null         |


### Members

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| user_id     | integer   | not null, fk |
| server_id   | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `user_id` references `Users` table
* `server_id` references `Drinks` table


### Servers

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | varchar   | not null     |
| image_url   | varchar   |              |
| private     | boolean   | not null     |
| owner_id    | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `owner_id` references `Users` table

### Channels

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | varchar   | not null     |
| server_id    | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `owner_id` references `Users` table


### Messages

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| content     | varchar   | not null     |
| channel_id  | integer   | not null, fk |
| owner_id    | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `channel_id` references `Servers` table
* `owner_id` references `Users` table