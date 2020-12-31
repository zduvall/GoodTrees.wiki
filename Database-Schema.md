Schema for PostgresQL using Sequelize ORM

![GoodTrees Database Schema](https://drive.google.com/uc?export=view&id=1s3g24gcrqGrKbNAWYUlCMjqRDCV-LpLw)

## Users

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| username       | string         | not null, unique, 20 chars or less |
| email          | string         | not null, unique, 60 chars or less |
| hashedPassword | string         | not null, 64 chars or less         |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |

### Model Associations:
* Sequelize `User` `belongsToMany` `models.Tree` through `ForestConnect` join table

## Trees 
| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| name           | string         | not null, unique, 50 chars or less |
| location       | text           | not null, unique                   |
| description    | text           | not null                           |
| addedBy        | int            | not null, references Users table   |
| avgDifficulty  | int            | default empty, 1 - 4               |
| avgFunFactor   | int            | default empty, 1 - 4               |
| avgViewFromTop | int            | default empty, 1 - 4               |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |

### Model Associations:
* Sequelize `Tree` `belongsTo` `models.User`
* Sequelize `Tree` `belongsToMany` `models.User` through `ForestConnection` join table

## ForestConnection 

| Attribute Name | Attribute Type |            Constraints           |
|:--------------:|:--------------:|:--------------------------------:|
| id             | int            | not null, primary key            |
| climbStatus    | boolean        | not null                         |
| favStatus      | boolean        | not null                         |
| userId         | int            | not null, references Users table |
| treeId         | int            | not null, references Trees table |
| createdAt      | datetime       | not null                         |
| updatedAt      | datetime       | not null                         |

### Model Associations
* This is the `User` - `Tree` join table, associations are taken care of in `Tree` and `User` associations

### Other details
* `climbStatus` frontend representations: `true` = "climbed", `false` = "want to climb"
* Stretch goal `favStatus` is available to toggle after a tree is in your forest, frontend representations: `true` = "favorite", false = "no indication"

## Reviews
* id SERIAL PK
* reviewText text
* treeId int FK >- Tree.id
* difficulty int #1-4, easy, medium, hard, danger seeker
* funFactor int #1-4,boring, okay, enjoyable, amazing
* viewFromTop int #1-4,dull, good, great, beautiful
* reviewer int FK >- User.id #required