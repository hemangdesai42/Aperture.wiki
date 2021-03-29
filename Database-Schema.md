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

