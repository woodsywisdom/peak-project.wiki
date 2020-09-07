# Users
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| email | string | not null |
| hashedPassword | binary string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* hasMany Routes created

# Routes
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| name | string | not null |
| mpId | integer |  |
| areaId | integer | not null, foreign key |
| location | string | not null |
| locationIds | string | not null |
| grade | string | not null |
| rating | numeric | not null |
| type | string | not null |
| length | numeric |  |
| pitches | numeric |  |
| creatorId | integer | not null, foreign key |
| isTopRope | boolean |  |
| approach | text |  |
| description | text |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* belongsTo an Area and User

# States 
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| name | string | not null |
| description | text |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* hasMany Areas

# Areas
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| name | string | not null |
| elevation | string | not null |
| stateId | integer | not null, foreign key |
| parentId | integer | foreign key |
| location | string | not null |
| locationIds | string | not null |
| approach | text | not null |
| description | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* belongsTo a State and optionally a parent Area
* has Many Routes and optionally more Areas
