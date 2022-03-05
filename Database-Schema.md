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
 | address | string | not null, unique |
 | city | string | not null | 
 | state | string | not null | 
 | country | string | not null |
 | image | text | not null | 
 | createdAt | datetime | not null | 
 | updatedAt | datetime | not null | 
* `userId` references `Users` table

## `Reviews`
| column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key | 
 | userId | integer | not null, foreign key |
 | listingId | integer | not null, foreign key |
 | reviewText | text | not null | 
 | rating | integer | not null | 
 | createdAt | datetime | not null | 
 | updatedAt | datetime | not null | 
* `userId` references `Users` table
* `listingId` references `Listings` table


![barebnb](https://user-images.githubusercontent.com/88907111/156896681-f21075fb-2493-40f3-8a30-2a7b9708740d.png)

