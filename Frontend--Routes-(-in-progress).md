# Frontend Routes 

| FE Route             | Backend API              |
| -----------          | ------------------------ |
| /signup              | POST /users              |
| /login               | GET /users               |
| /chat                | POST /cars               |  
| /profile             | GET /cars                |
| /messages            | GET /cars/:id            |
|                      | DELETE /cars/:id         |
|                      | POST /favorites/:car_id  |
|                      | DELETE /favorites/:car_id| 
| /profile/:id/edit    | UPDATE /profile/:id      |
| /messages/:id/delete | DELETE /messages/:msg_id | 
|                      |                          |