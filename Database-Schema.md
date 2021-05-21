## [🧙🏽‍♂️View the fantastically colorful version here🔮](https://drawsql.app/jemcodes/diagrams/hobbetsy)

## Main Features

### Users
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| username    | varchar(50)  | not null, unique      |
| email       | varchar(255) | not null, unique      |
| hashedPW    | bytea        | not null              |
| gold        | float        |                       |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |

### Products
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| title       | varchar(255) | not null              |
| image       | text         | not null              |
| price       | float        | not null              |
| description | text         | not null              |
| lore        | varchar(255) |                       |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |

### Reviews
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| rating      | integer      | not null              |
| review      | text         | not null              |
| user_id     | integer      | not null              |
| product_id  | integer      | not null              |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |

### Carts
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| user_id     | integer      | not null              |
| product_id  | integer      | not null              |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |

## Bonus Features

### Categories
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| category    | varchar(50)  | not null              |
| product_id  | integer      | not null              |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |

### Favorites
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| favorited   | boolean      | not null              |
| user_id     | integer      | not null              |
| product_id  | integer      | not null              |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |