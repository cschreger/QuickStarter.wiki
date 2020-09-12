**`users`**

| column name           | data type  	| details    	                |
|-----------------	|----------	|---------------------------	|
| id            	| integer   	| primary key, not null        	|
| name            	| string   	| not null, indexed         	|
| email           	| string   	| not null, indexed, unique 	|
| password_digest 	| string   	| not null                  	|
| session_token   	| string   	| not null, indexed, unique     |
| created_at      	| datetime 	| not null                  	|
| updated_at      	| datetime 	| not null                  	|


`Index on name`  return
`Index on email, unique: true`. return 
`Index on session_token, unique: true`
* has_many projects
* has_many backings
* has_many backed projects



***



**`projects`**:

| column name           | data type  	| details    	                     |
|-----------------	|----------	|---------------------------	     |
| id            	| integer   	| primary key, not null              |
| title            	| string   	| not null         	             |
| description           | text   	| not null, 	                     |
| goal_funding  	| integer   	| not null                           |
| creator_id   	        | integer   	| not null, indexed, foreign key     |
| category_id   	| integer   	| not null, indexed, foreign key     |
| location_id   	| integer   	| not null, indexed, foreign key     |
| campaign_end_date     | datetime      | not null                           |
| created_at      	| datetime 	| not null            	             |
| updated_at      	| datetime 	| not null             	             |


`Index on creator_id, references id in users table`
`Index on category_id, references id in categories table`
`Index on location_id, references id in locations table`
* belongs_to creator
* belongs_to category
* belongs_to location
* has_one_attached media
* has_many rewards
* has_many backings


***


**`rewards`**:

| column name           | data type  	| details    	                     |
|-----------------	|----------	|---------------------------	     |
| id            	| integer   	| primary key, not null              |
| project_id            | integer   	| not null, indexed, foreign key     |
| title            	| string   	| not null         	             |
| description           | text   	| not null 	                     |
| delivery_date 	| date   	| not null                           |
| pledge_amt  	        | integer   	| not null                           |
| ship_to               | string        | not null                           |
| created_at      	| datetime 	| not null            	             |
| updated_at      	| datetime 	| not null             	             |


`Index on project_id, reference id in projects table`
* belongs_to project



***

**`backings`**:

| column name           | data type  	| details    	                     |
|-----------------	|----------	|---------------------------	     |
| id            	| integer   	| primary key, not null              |
| backer_id             | integer   	| not null, indexed, foreign key     |
| project_id            | integer   	| not null, indexed, foreign key     |
| reward_id             | integer   	| not null, indexed, foreign key     |
| created_at      	| datetime 	| not null            	             |
| updated_at      	| datetime 	| not null             	             |


`Index on backer_id, references id in users table`
`Index on reward_id, references id in rewards table`
`Index on project_id, references id in projects table`
* belongs_to backer
* belongs_to reward
* belongs_to project

***

**`categories`**:

| column name           | data type  	| details    	                     |
|-----------------	|----------	|---------------------------	     |
| id            	| integer   	| primary key, not null              |
| category           	| string   	| not null                           |

* has_many projects

