# Database Schema
![image](https://user-images.githubusercontent.com/95194326/172237528-403fc167-81d3-4331-998a-fbe2e3143b2c.png)


## Users 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| firstName   | varchar   | not null              |
| lastName    | varchar   | not null              |
| email       | varchar   | not null, unique      |
| password    | varchar   | not null, unique      |
| createdAt   | timestamp |                       |

## Bookshelves
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null              |
| name        | varchar   | not null              |

* ```userId``` References: ```users``` table

## MangaBookshelves
| column name | data type | details               |
|-------------|-----------|-----------------------|
| bookshelfId | int       | not null, foreign key |
| mangaId     | int       | not null, foreign key |

* ```bookshelfId``` References: ```bookshelves``` table
* ```mangaId``` References: ```mangas``` table


## Mangas
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| covering    | varchar   | not null     |
| title       | varchar   | not null     |
| author      | varchar   | not null     |
| description | text      | not null     |
| genre       | varchar   | not null     |
| releaseDate | timestamp |              |


## Reviews
| colum name | data type | details               |
|------------|-----------|-----------------------|
| id         | integer   | not null, primary key |
| userId     | integer   | not null              |
| mangaId    | integer   | not null              |
| createdAt  | timestamp | not null              |
| rating     | numeric   | not null              |
| comment    | text      |                       |

* ```userId``` references ```users``` table
* ```mangaId``` references ```mangas``` table