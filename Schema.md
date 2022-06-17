### Users

| Column Name     	| Data type 	| Details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`           	| `integer`   	| `not null, primary key`     	|
| `username`        	| `string`    	| `not null, indexed, unique` 	|
| `email`           	| `string`    	| `not null, indexed, unique` 	|
| `password_digest` 	| `string`    	| `not null`                  	|
| `session_token`   	| `string`    	| `not null, indexed, unique` 	|
| `created_at`      	| `datetime` 	| `not null`                  	|
| `updated_at`      	| `datetime`  	| `not null`                  	|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many reviews
* has_many likes

### Reviews

| Column Name 	| Data type 	| Details                   	|
|-------------	|-----------	|---------------------------	|
| id          	| integer   	| not null, primary key     	|
| body        	| string    	| not null	                |
| user_id     	| string    	| not null, indexed, foreign Key|
| created_at  	| string    	| not null                  	|
| updated_at  	| string    	| not null               	|

user_id references users
index on user_id
belongs_to user

### Likes

### Resturants