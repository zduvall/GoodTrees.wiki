Schema for PostgresQL using Sequelize ORM

![GoodTrees Database Schema](https://drive.google.com/uc?export=view&id=1lxC-LSjAs8rs5HvG68wJAMBF-jp6oZ6A)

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
* Sequelize `User` `belongsToMany` `models.Tree` through `ForestConnect` join table, `otherKey: 'treeId'`, `foreignKey: 'userId'`
* Sequelize `User` `hasMany` `models.Review`
* Sequelize `User` `hasMany` `models.Tree`

## Trees 
| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| name           | string         | not null, unique, 50 chars or less |
| location       | text           | not null, unique                   |
| description    | text           | not null                           |
| addedBy        | int            | not null, references Users table   |
| avgDifficulty  | numeric(3,2)   | default empty, 1 - 4               |
| avgFunFactor   | numeric(3,2)   | default empty, 1 - 4               |
| avgViewFromTop | numeric(3,2)   | default empty, 1 - 4               |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |

### Model Associations:
* Sequelize `Tree` `belongsTo` `models.User`
* Sequelize `Tree` `hasMany` `models.Review`
* Sequelize `Tree` `belongsToMany` `models.User` through `ForestConnection` join table, `otherKey: 'userId'`, `foreignKey: 'treeId'`

### Other details
* `avgDifficulty` frontend representations: easy, medium, hard, danger
* `avgFunFactor` frontend representations: boring, okay, enjoyable, amazing
* `avgViewFromTop` frontend representations: dull, good, great, mesmerizing


## ForestConnections 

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
* This is the `User` - `Tree` join table, associations are taken care of in those associations

### Other details
* `climbStatus` frontend representations: `true` = "climbed", `false` = "want to climb"
* Stretch goal: `favStatus` is available to toggle after a tree is in your forest
  * Frontend representations: `true` = "favorite", false = "no indication"

## Reviews

| Attribute Name | Attribute Type |            Constraints           |
|:--------------:|:--------------:|:--------------------------------:|
| id             | int            | not null, primary key            |
| reviewText     | text           |                                  |
| treeId         | int            | not null, references Trees table |
| reviewer       | int            | not null, references Users table |
| difficulty     | int            | default empty, 1 - 4             |
| funFactor      | int            | default empty, 1 - 4             |
| viewFromTop    | int            | default empty, 1 - 4             |
| createdAt      | datetime       | not null                         |
| updatedAt      | datetime       | not null                         |

### Model Associations:
* Sequelize `Review` `belongsTo` `models.User`
* Sequelize `Review` `belongsTo` `models.Tree`

### Other details
* `difficulty` frontend representations in form dropdown: easy, medium, hard, danger
* `funFactor` frontend representations in form dropdown: boring, okay, enjoyable, amazing
* `viewFromTop` frontend representations in form dropdown: dull, good, great, mesmerizing