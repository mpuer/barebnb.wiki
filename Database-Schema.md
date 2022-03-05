## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key | 
 | username | string(20) | not null, unique | 
 | email | string(50) | not null, unique | 
 | hashedPassword | string | not null | 
 | createdAt | datetime | not null | 
 | updatedAt | datetime | not null | 

## `Listings`
| column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key | 
 | userId | integer | not null, foreign key | 
 | address | varchar | not null, unique |
 | city | varchar | not null, unique | 
 | state | varchar | not null, unique | 
 | country | varchar | not null, unique | 