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
 | username | string(20) | not null, unique | 
 | email | string(50) | not null, unique | 
 | hashedPassword | string | not null | 
 | createdAt | datetime | not null | 
 | updatedAt | datetime | not null | 