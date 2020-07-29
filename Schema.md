**users**:

| column name           | data type  	| details    	                |
|-----------------	|----------	|---------------------------	|
| id            	| integer   	| primary key, not null        	|
| name            	| string   	| not null, indexed         	|
| email           	| string   	| not null, indexed, unique 	|
| password_digest 	| string   	| not null                  	|
| session_token   	| string   	| not null, indexed, unique     |
| created_at      	| datetime 	| not null                  	|
| updated_at      	| datetime 	| not null                  	|


* Index on name
* Index on email, unique: true
* Index on session_token, unique: true
* has_many projects



***



**Projects**:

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


* Index on creator_id, references Id in users table
* Index on category_id, references Id in categories table
* Index on location_id, references Id in locations table
* belongs_to user
* belongs_to category
* belongs_to location


***



**Rewards**:

id: integer; primary key, not null

project_id: integer; foreign key, indexed, not null

title: string; not null

description: text; not null

delivery_date: date; not null

pledge_amt: integer; not null

ship_to: str; not null

created_at: date; not null

updated_at: date; not null

* Index on project_id





**Backings**:

id: integer; primary key, not null

backer_id: integer; foreign key, not null, indexed

project_id: integer; foreign key, not null, indexed

reward_id: integer; foreign key, not null, indexed

created_at: date; not null

updated_at: date; not null

* Index on backer_id
* Index on reward_id
* Index on project_id



**Categories**:

id: integer; primary key, not null

category: string; not null
