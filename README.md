# User Database API

## Project Overview

The **User Database API** is a backend REST API built using Node.js, Express.js, MongoDB, and Mongoose.
It allows basic **CRUD operations** (Create, Read, Update, Delete) for managing user data in a MongoDB database.

This project demonstrates how to integrate a Node.js backend with a MongoDB database using Mongoose schemas and models.

---

## Technologies Used

* Node.js
* Express.js
* MongoDB
* Mongoose
* dotenv
* Nodemon

---

## Features

* Connect Node.js application to MongoDB
* Create a user
* Retrieve all users
* Retrieve a user by ID
* Update user information
* Delete a user
* Use of Mongoose schemas and models
* RESTful API design

---

## Project Structure

```
user-database-api
│
├── config
│   └── db.js
│
├── models
│   └── User.js
│
├── routes
│   └── userRoutes.js
│
├── .env
├── package.json
└── server.js
```

---

## Installation

### 1. Clone the Repository

```
git clone <repository-url>
cd user-database-api
```

### 2. Install Dependencies

```
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory.

Example:

```
MONGO_URI=mongodb://127.0.0.1:27017/userDatabase
PORT=5000
```

---

## Running the Project

Start the server using nodemon:

```
npm run dev
```

Or run normally:

```
npm start
```

Server will run on:

```
http://localhost:5000
```

---

## API Endpoints

### Create User

POST `/api/users`

Example Request Body:

```json
{
  "name": "Bilal",
  "email": "bilal@example.com",
  "age": 22
}
```

---

### Get All Users

GET `/api/users`

---

### Get User by ID

GET `/api/users/:id`

---

### Update User

PUT `/api/users/:id`

Example Body:

```json
{
  "name": "Updated Name",
  "age": 25
}
```

---

### Delete User

DELETE `/api/users/:id`

---

## Testing the API

You can test the API using tools such as:

* Postman
* Thunder Client
* cURL

---

## Learning Outcomes

This project demonstrates:

* Understanding of NoSQL databases
* Creating and using Mongoose schemas
* Building REST APIs with Express
* Connecting Node.js applications with MongoDB
* Performing CRUD operations on a database

---

## Author

Bilal
