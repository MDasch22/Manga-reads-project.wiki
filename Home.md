# Welcome to the Mangareads Project wiki!

This example will be based on [Goodreads](https://www.goodreads.com/)

Mangareads, a [Goodreads](https://www.goodreads.com/) clone, is a site for readers and manga recommendations that allows users to publicly access to a wide variety of different mangas. 


## [Feature List](https://github.com/MDasch22/Manga-reads-project/wiki/MVP-Feature-List)

List of user stories for each feature and their respective acceptance criteria. 

## [User Stories and Acceptance Criteria](https://github.com/MDasch22/Manga-reads-project/wiki/User-Stories)

List of user stories for each feature and their respective acceptance criteria

## [Database Schema](https://github.com/MDasch22/Manga-reads-project/wiki/DataBase-Schema)

Schema of the PostgresQL database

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

## [API Documentation](https://github.com/MDasch22/Manga-reads-project/wiki/API-Documentation)

API routes that return JSON and that will be used by the frontend routes for accessing the database from the backend

## [Frontend Routes](https://github.com/MDasch22/Manga-reads-project/wiki/Frontend-Routes)

Routes that return an HTML page that the user can interact with