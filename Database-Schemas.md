![Database Schema](https://user-images.githubusercontent.com/86331220/148611457-2b99871f-5925-4192-95dd-159c26ceb28b.png)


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

- `userId` references `Users`


## Notes
| Column Name | Datatype  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| userId      | INTEGER   | NOT NULL, FK |
| notebookId  | INTEGER   | NOT NULL, FK |
| title       | STRING    | NOT NULL     |
| content     | STRING    | NOT NULL     |
| createdAt   | TIMESTAMP | NOT NULL     |
| updatedAt   | TIMESTAMP | NOT NULL     |

- `userId` references `Users`
- `notebookId` references `Notebook`