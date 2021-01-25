Database Schema
---
Schema for PostgreSQL using SQLAlchemy and Flask.


Users:
| column name | data type | details |
|---|---|---|
| id | int | not null, pk |
| username | str | not null, unique |
| email | str | not null, unique |
| hashed_password | string | not nullable |
| songs | int | fk Songs.id |
| annotations | int | fk Annotations.id |
| comments | int | fk Comments.id |
| votes | int | fk Votes.id |
- unique `username`
- unique `email`
- `songs` references `Songs` Table
- `Users` `hasmany` `Songs` association
- `Users` `hasmany` `Annotations` association
- `Users` `hasmany` `Comments` association
- `Users` `hasmany` `Votes` association

Songs:
| column name | data type | details |
|---|---|---|
| id | int | not null, pk |
| artist | str | not null |
| title | str | not null |
| album | str | not null |
| lyrics | text | not null |
| song_url | text |
| media_url | text |
| user_Id | int | not null, fk Users.id |
| annotations | int | fk Annotations.id |
| comments | int | fk Comments.id |
| votes | int | fk Votes.id |
- `Songs` `belongsTo` `Users`  Table
- `user_Id` references `Users` Table
- `annotations` references `Annotations` Table
- `comments` references `Comments` Table
- `votes` references `Votes` Table
- `Songs` `hasmany` `annotations`
- `Songs` `hasmany` `comments`
- `Songs` `hasmany` `votes`

Annotations:
| column name | data type | details |
|---|---|---|
| id | int | not null, pk |
| song_facts | text | not null |
| user_Id | int | not null, fk Users.id |
| song_Id | int | not null, fk Songs.id |
- `Annotations` `belongsTo` `Songs` Table
- `user_Id` references `Users` Table
- `song_Id` references `Songs` Table


Comments:
| column name | data type | details |
|---|---|---|
| id | int | not null, pk |
| user_comment | text | not null |
| user_Id | int | not null, fk Users.id |
| song_Id | int | not null, fk Songs.id |
- `Comments` `belongsTo` `Songs` Table
- `user_Id` references `Users` Table
- `song_Id` references `Songs` Table

Votes:
| column name | data type | details |
|---|---|---|
| id | int | not null, pk |
| votes | int | not null |
| user_Id | int | not null, fk Users.id |
| song_Id | int | not null, fk Songs.id |
- `Votes` `belongsTo` `Songs` Table
- `user_Id` references `Users` Table
- `song_Id` references `Songs` Table