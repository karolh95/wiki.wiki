| Method | URL | Action name | Alternative |
|:-:|:-|:-|:-|
| **POST**   | `/resource`     | Creates resource          | |
| **GET**    | `/resource`     | Get resources             | Searching, sorting, pagination |
| **GET**    | `/resource/:id` | Get resource by **id**    | Throws `NotFoundException` |
| **PUT**    | `/resource/:id` | Update resource by **id** | Creates resource  |
| **PATCH**  | `/resource/:id` | Update resource by **id** | Throws `NotFoundException` |
| **DELETE** | `/resource/:id` | Delete resource by **id** | Throws `NotFoundException` |