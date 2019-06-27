
users
---
| column name |	data type |	details |
| --- | --- | --- |
| id |	integer |	not null, primary key
| username |	string |	not null, indexed, unique
| email |	string |	not null, indexed, unique
| password_digest |	string |	not null
| session_token |	string |	not null, indexed, unique
| created_at |	datetime |	not null
| updated_at |	datetime |	not null

* index on username, unique: true
* index on email, unique: true* 
* index on session_token, unique: true

Reviews
----
column name |	data type |	details
--- | --- | ---
id |	integer |	not null, primary key
body |	text |	not null
rating | float | not null
author_id |	integer |	not null, indexed, foreign key
beer_id | integer | not null, indexed, foreign key
created_at |	datetime |	not null
updated_at |	datetime |	not null

* author_id references users
* index on author_id
* index on brewery

Beers
----
column name |	data type |	details
--- | --- | ---
id |	integer |	not null, primary key
name |	string |	not null
ABV | float | not null
IBU | float | not null
brewery_id | integer | not null, indexed, foreign key
created_at |	datetime |	not null
updated_at |	datetime |	not null

* index on brewery

Breweries
----
column name |	data type |	details
--- | --- | ---
id |	integer |	not null, primary key
name |	string |	not null
location | string | not null
created_at |	datetime |	not null
updated_at |	datetime |	not null







