https://dbdiagram.io/d/60621a2aecb54e10c33dd035

# Users
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | string       | not null, unique            |
| username        | string         | not null, unique            |
| password        | string.binary       | not null                    | 
| email           | string         | not null, unique            |
| bio             | text         |            |

# Photos
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| photo           | string(url)       | not null      |
| albumId         | integer       |      |
| userId          | integer        | not null|
| created_date    | date          | not null      |
      
        * userId references Users table
        * albumId references Albums table

# Albums
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name            | string       | not null       |
| userId          | integer       | not null, Foreign Key      |
| description     | text         | not null,            |
| createdAt       | date          | not null      |

        * userId references Users table

# Comments
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| userComment     | text        | not null      |
| userId          | integer           | not null       |
| photoId         | integer           | not null      |

        * userId references Users table
        * photoId references Photos table

# Tags
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| photoId         | integer       | not null, Foreign Key      |
| tagName         | string       | not null    |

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


       