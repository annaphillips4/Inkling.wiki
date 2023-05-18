# **Database Schema**

## `users`

| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| first_name         | string    | not null,                 |
| last_name          | string    | not null,                 |
| username          | string    | not null, unique          |
| email             | string    | not null, indexed, unique |
| hashed_password    | string    | not null,                 |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `notebooks`
| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| name   | string | not null, default:'Untitled' |
| color | string |  |
| notes | text | |
| userId | integer | not null, foreign key |

* `userId` references `users` table

## `notes`
| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id                | integer   | not null, primary key     |
| name   | string | not null, default:'Untitled' |
| content | text | |
| editAuth | integer | foreign key |
| notebookId | integer | foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `editAuth` references `users` table
* `notebookId` references `notebooks` table