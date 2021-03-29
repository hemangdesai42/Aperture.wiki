# Users
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | varchar       | not null, unique            |
| username        | email         | not null, unique            |
| password        | varchar       | not null                    | 
| email           | email         | not null, unique            |
| followers       | integer       | not null,                   |
| following       | integer       | not null,                   |

# Photos
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| photo           | image       | not null      |
| albumId         | integer       |      |
| userId          | string        | not null|
| likes           | integer       |       |
| created_date    | date          | not null      |
| tagsId          | varchar        |     |
         
        * userId references Users table
        * albumId references Albums table
# Albums
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | varchar       | not null       |
| photoId         | integer       | not null, Foreign Key      |
| userId          | integer       | not null, Foreign Key      |
| created_date    | date          | not null      |
| likes           | integer       |          |

        * userId references Users table
        * photoId references Photos Table

# Comments
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| comment         | string        | not null      |
| userId          | integer           | not null       |
| photoId         | integer           | not null      |

        * userId references Users table
        * photoId references Photos table

# Tags
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| userId          | integer       | not null       |
| photoId         | integer       | not null, Foreign Key      |
| tags            | varchar       |              |

        * userId references Users table
        * photoId references Photos table

       