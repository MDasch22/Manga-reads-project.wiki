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