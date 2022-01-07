![Database Schema](https://user-images.githubusercontent.com/86331220/148610647-d9811dd7-6b17-4f83-96a4-d030f34828ec.png)

## Users
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| userName       | STRING(100)   | NOT NULL, UNIQUE |
| email          | STRING(255)   | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |
| createdAt      | TIMESTAMP     | NOT NULL         |
| updatedAt      | TIMESTAMP     | NOT NULL         |

## Notebook
| Column Name | Datatype    | Constraints  |
|-------------|-------------|--------------|
| id          | INTEGER     | PK, NOT NULL |
| userId      | INTEGER     | NOT NULL, FK |
| title       | STRING(100) | NOT NULL     |
| userId      | INTEGER     | NOT NULL, FK |
| createdAt   | TIMESTAMP   | NOT NULL     |
| updatedAt   | TIMESTAMP   | NOT NULL     |

- `userId` references `Users` table
- `isPublic` has default of `false`

## Notes
| Column Name | Datatype  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| content     | TEXT      | NOT NULL     |
| createdAt   | TIMESTAMP | NOT NULL     |
| userId      | INTEGER   | NOT NULL, FK |
| wishListId  | INTEGER   | NOT NULL, FK |
