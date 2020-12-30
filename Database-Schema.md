Schema for PostgresQL using Sequelize ORM

## Users
* id SERIAL PK
* username VARCHAR(50) #required unique
* hashedPassword VARCHAR(64) #required
* email VARCHAR(40) #required unique
* climberScore int #defaults zero

## Trees 
* id SERIAL PK
* name VARCHAR(50) #required unique
* description text #required
* location text #required unique
* avgDifficulty int #default empty
* avgFunFactor int #default empty
* avgViewFromTop int #default empty
* addedBy int FK >- User.id

## ForestConnection (Person >-< Tree join table)
* id SERIAL PK
* climbStatus VARCHAR(20) #climbed, wantToClimb
* favStatus BOOLEAN #default false, (front-end checkbox available after in forest)
* userId int FK >- User.id #required
* treeId int FK >- Tree.id #required

## Reviews
* id SERIAL PK
* reviewText text
* treeId int FK >- Tree.id
* difficulty VARCHAR(20) #easy, medium, hard, danger seeker
* funFactor VARCHAR(20) #boring, okay, enjoyable, amazing
* viewFromTop VARCHAR(20) #dull, good, great, beautiful
* reviewer int FK >- User.id #required

![GoodTrees Database Schema](https://drive.google.com/uc?export=view&id=1gyRzIhSXCRNXQ8Z7Q_rEbZ9C5bOa6kbc)
