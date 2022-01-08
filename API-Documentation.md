# API-Routes

## Notebooks
A logged in user would be able to edit or delete one of their own Notebooks without causing a refresh/redirect.

- `GET /notebooks`
- `GET /notebooks/:id`
- `POST /notebooks/:id/comments`
- `POST /notebooks/:id`
- `DELETE /notebooks/:id`


## Items
For logged in users, this page displays their own personal notes. 
A logged in user would be able to edit or delete a note without causing a refresh/redirect.

- `GET /notes/:id`
- `POST /notes/:id`
- `DELETE /notes/:id`
