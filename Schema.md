### Users

| Column Name     	| Data type 	| Details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`           	| `integer`   	| `not null, primary key`     	|
| `username`           	| `string`    	| `not null, indexed, unique` 	|
| `password_digest` 	| `string`    	| `not null`                  	|
| `session_token`   	| `string`    	| `not null, indexed, unique` 	|
| `created_at`      	| `datetime` 	| `not null`                  	|
| `updated_at`      	| `datetime`  	| `not null`                  	|

* index on username, unique: true
* index on session_token, unique: true
* has_many reviews
* has_many likes

### Reviews

| Column Name 	| Data type 	| Details                   	|
|-------------	|-----------	|---------------------------	|
| id          	| integer   	| not null, primary key     	|
| author_id    	| integer    	| not null, indexed, foreign Key|
| restaurant_id | integer    	| not null, indexed, foreign Key|
| body        	| string    	| not null	                |
| rating        | integer    	| not null	                |
| created_at  	| string    	| not null                  	|
| updated_at  	| string    	| not null               	|

* author_id references users
* index on user_id
* index on rating
* belongs_to user

### Likes

| Column Name 	| Data type 	| Details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| liker_id     	| integer   	| not null, indexed, foreign key 	|
| comment_id  	| integer   	| not null, indexed, foreign key 	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|

* liker_id references users
* comment_id references comments
* index on [:comment_id, :liker_id], unique: true
* belongs_to comment
* belongs_to user

### Resturants
| Column Name 	| Data type 	| Details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| name        	| string   	| not null, indexed          	        |
| comment_id  	| integer   	| not null, indexed, foreign key 	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|

* comment_id references comments
* index on name
* index on comment_id
* has many comments
* location to be added