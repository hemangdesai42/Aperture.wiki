https://dbdiagram.io/d/60621a2aecb54e10c33dd035

# Users
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | varchar       | not null, unique            |
| username        | varchar         | not null, unique            |
| password        | varchar       | not null                    | 
| email           | email         | not null, unique            |
| bio             | text         |            |

# Photos
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| photo           | image(url)       | not null      |
| albumId         | integer       |      |
| userId          | integer        | not null|
| created_date    | date          | not null      |
      
        * userId references Users table
        * albumId references Albums table

# Albums
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | varchar       | not null       |
| userId          | integer       | not null, Foreign Key      |
| created_date    | date          | not null      |
| description             | text         | not null,            |

        * userId references Users table

# Comments
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| comment         | text        | not null      |
| userId          | integer           | not null       |
| photoId         | integer           | not null      |

        * userId references Users table
        * photoId references Photos table

# Tags
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| photoId         | integer       | not null, Foreign Key      |
| TagName         | varchar       | not null    |

        * photoId references Photos table

# Likes (Bonus)
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| userId          | integer       | not null       |
| photoId         | integer       | not null      |
| albumId         | integer       | not null      |

        * userId references Users table
        * photoId references Photos table
        * albumId references Albums table

# Followers/Following (Bonus)
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| userId          | integer       | not null       |

         * userId references Users table


       