# Database Schema

## Users 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| firstName   | varchar   | not null              |
| lastName    | varchar   | not null              |
| email       | varchar   | not null, unique      |
| password    | varchar   | not null, unique      |
| role        | enum      | not null              |
| createdAt   | timestamp |                       |

## bookshelves
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null              |
| name        | varchar   | not null              |

## mangaBookshelves
| column name | data type | details               |
|-------------|-----------|-----------------------|
| bookshelfId | int       | not null, primary key |
| mangaId     | int       | not null              |