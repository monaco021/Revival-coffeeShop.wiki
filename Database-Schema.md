Schema for PostgresQL using Sequelize ORM

## `Users`
| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |
| username       | string    | not null, indexed, unique      |
| email          | string    | not null, indexed, unique      | 
| hashedPassword | string    | not null                       |
| createdAt      | datetime  | not null                       |
| updatedAt      | datetime  | not null                       |

* unique username
* unique email
* Sequelize `hasMany` `Products` association
* Sequelize `hasMany` `Reviews` association
* Sequelize `hasOne` `ShoppingCart` association

## `Products`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| name           | string    | not null              |
| brandName      | string    | not null              | 
| roast          | string    | not null              |
| price          | integer   | not null              |
| imageLink      | string    | not null              |
| description    | text      | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* Sequelize `belongsToMany` `Shoppingcarts` as `productId` association
* Sequelize `belongsToMany` `reviews` as`Coffee Reviews` assocation

## `Reviews`
| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |         
| userId         | integer   | not null, indexed, foreignKey  | 
| productId      | integer   | not null, indexed, foreignKey  |
| message        | text      | not null,                      |
| createdAt      | datetime  | not null                       |
| updatedAt      | datetime  | not null                       |

* Sequelize `belongsToMany` `Users` through `userId` association
* Sequelize `belongsToMany` `Products` through `productId` association


## `shoppingCarts`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | not null, foreignKey  | 
| productId      | integer   | not null, foreignKey  |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* userId references Users table
* productId references Products table
* Sequelize `hasMany` Users association

## `ProductToShoppingCart`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| productId      | integer   | not null, foreignKey  | 
| shoppingCartId | integer   | not null, foreignKey  |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* productId references Products table 
* shoppingCartId references ShoppingCart table