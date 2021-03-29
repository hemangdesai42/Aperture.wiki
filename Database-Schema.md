# Users
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| firstName       | varchar       | not null, unique      |
| lastName        | varchar       | not null, unique       |
| username        | email         | not null, unique      |
| password        | varchar       | not null       |
| email           | email         | not null, unique      |
| playlist        | data          |   |
| uploaded_song   | varchar       |      |

# Songs
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| title           | varchar       | not null      |
| album           | varchar       |      |
| release_date    | date          | not null      |
| userId        | string        | not null, foreign key >- User.id |
| like            | boolean       |       |
         
            * userId references User table

# Comments
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| userId          | int       | not null       |
| songId          | int        | not null      |

        * userId references User table
        * songId references Songs table
       