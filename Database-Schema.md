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
| public | boolean | default:False |
| userId | integer | foreign key |
| notebookId | integer | foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `userId` references `users` table
* `notebookId` references `notebooks` table

## `user_note`
| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| userId | integer | foreign key |
| noteId | integer | foreign key |
| editPriv | boolean | default:false |

* `userId` references `users` table
* `noteId` references `notes` table

![Inkling](https://github.com/annaphillips4/Inkling/assets/108772661/515d65f2-1840-4c29-81d4-3a35e5aae4eb)
