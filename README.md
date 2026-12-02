# RecipeHub Backend API

## Overview

This repository contains the Node.js, Express and MongoDB backend for **RecipeHub**.

## Related Links

- **Backend API:** [Deployed Backend URL](https://recipe-sharing-app-backend-a5lk.onrender.com/)
- **Frontend Application:** [Deployed Frontend URL](https://recipe-sharing-app-frontend.netlify.app/)
- **Frontend Repository:** [Frontend Repository](https://github.com/shaidaamo/Recipe-Sharing-app-frontend)

## Technologies Used

- Node.js
- Express
- MongoDB
- Mongoose
- JSON Web Tokens or session authentication
- bcrypt
- dotenv
- Morgan
- Jest
- Supertest


## Features

- User registration
- User login and logout
- Authentication middleware
- CRUD API endpoints
- Request validation
- MongoDB relationships
- Rate Limiting
- Clear Error Handling with proper status codes
- Search and filtering
- Automated API tests



## Project Structure

```text
server/
├── .github/
├── config/
├── controllers/
├── middleware/
├── models/
├── routes/
├── tests/
├── app.js
└── server.js
```

### Folder Responsibilities

| Folder        | Purpose                                         |
| ------------- | ----------------------------------------------- |
| `config`      | Database and application configuration          |
| `controllers` | HTTP request and response handling              |
| `middleware`  | Authentication, validation and error middleware |
| `models`      | Mongoose schemas and models                     |
| `routes`      | Express route definitions                       |
| `tests`       | Automated tests                                 |
| `app.js`      | Express application configuration               |
| `server.js`   | Database connection and server startup          |

## Getting Started

### Prerequisites

Install:

- node.js
- MongoDB locally or a MongoDB Atlas account

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/shaidaamo/Recipe-Sharing-app-backend
cd Recipe-Sharing-app-backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create the environment file

Create `.env` in the root directory:

```env
PORT=3000
MONGODB_URI=your-connection-string
CLIENT_URL=http://localhost:5173
JWT_SECRET=unique-password-no-one-would-guess
```


### 4. Start the development server

```bash
npm run dev
```

The API should be available at:

```text
http://localhost:3000
```

## Database Models

### User

| Field       | Type   | Rules                       |
| ----------- | ------ | --------------------------- |
| `username`  | String | Required, unique, trimmed   |
| `email`     | String | Required, unique, lowercase |
| `password`  | String | Required, hashed            |
| `role`      | String | `user`            |
| `createdAt` | Date   | Generated automatically     |
| `updatedAt` | Date   | Generated automatically     |

### Recipe

| Field       | Type   | Rules                       |
| ----------- | ------ | --------------------------- |
| `title `  | String | Required   |
| `description`     | String | Required |
| `ingredients`  | String | Required            |
| `steps`      | String |            |
| `cookTime` | Number   |     |
| `category` | String     | `enum:['Breakfast','Lunch','Dinner','Dessarts']`
| `image`      | String |            |
| `author` | ObjectId   |  ref: `User`   |
| `createdAt` | Date   | Generated automatically     |
| `updatedAt` | Date   | Generated automatically     |

### Review

| Field       | Type   | Rules                       |
| ----------- | ------ | --------------------------- |
| `recipe`  | ObjectId |     |
| `rating`     | String |  |
| `reviewText`  | String | Required            |
| `owner`      | ObjectId | ref : `User`          |
| `createdAt` | Date   | Generated automatically     |
| `updatedAt` | Date   | Generated automatically     |



## Entity Relationships

![alt text](image.png)



## API Base URL

Local development:

```text
http://localhost:3000
```

Production:

```text
https://your-deployed-api.com
```

## Endpoints

### Recipes

| Method   | Endpoint                   | Access        | Description      |
| -------- | -------------------------- | ------------- | ---------------- |
| `GET`    | `/api/recipes`            | Public        | Get recipes     |
| `GET`    | `/api/recipes/:recipeId` | Public        | Get one recipe  |
| `POST`   | `/api/recipes`            | Authenticated | Create a recipe |
| `PATCH`  | `/api/recipes/:recipeId` | Owner   | Update a recipe |
| `DELETE` | `/api/recipes/:recipeId` | Owner   | Delete a recipe |

### Reviews

| Method   | Endpoint                   | Access        | Description      |
| -------- | -------------------------- | ------------- | ---------------- |
| `POST`    | `/api/recipes/:recipeId/reviews`            | Public        | Create a review     |
| `DELETE`    | `/api/recipes/:recipeId/reviews/reviewIds` | Owner        | Delete a review  |

## Status Codes
Use these or any other status codes you implemented

| Status | Meaning in this API                |
| -----: | ---------------------------------- |
|  `200` | Successful request                 |
|  `201` | Resource created                   |
|  `204` | Successful deletion with no body   |
|  `400` | Invalid request                    |
|  `401` | Authentication required or invalid |
|  `403` | Authenticated but not permitted    |
|  `404` | Resource not found                 |
|  `409` | Resource conflict                  |
|  `429` | Too many requests                  |
|  `500` | Unexpected server error            |

## Testing

Run tests:

```bash
npm test
```

Tests should use a dedicated test database or an in-memory database.

## Future Enhancements


## Team Members

| Name         | GitHub           | Responsibilities       |
| ------------ | ---------------- | ---------------------- |
| Shaima Ahmed | https://github.com/Shaima-AA | CSS, Create, All Recipes, Recipe Details Pages, Routes, Review Model  |
| Shaidaa S.Ali | https://github.com/shaidaamo | Services File, Controllers, Recipe Model, Edit page,Homepage,My-recipes page |


## Credits
1. E- mail: shaimaawadh55@gmail.com
2. E- mail: Shaidasayedali03@gmail.com


