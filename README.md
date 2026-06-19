# DecodeLabs Project 3 --- Database Integration

## Overview

This project demonstrates backend database integration with a RESTful
API. It connects a Node.js application with MongoDB and implements CRUD
operations for user data.

## Features

-   MongoDB database connection using Mongoose
-   User schema design with validation rules
-   RESTful API endpoints for user management
-   Data validation and integrity checks
-   Environment variable configuration
-   CORS support

## Tech Stack

-   Node.js
-   Express.js
-   MongoDB
-   Mongoose
-   dotenv
-   express-validator
-   CORS

## Project Structure

    decodelabs-p3/
    │
    ├── config/
    │   └── db.js              # MongoDB connection setup
    │
    ├── models/
    │   └── User.js            # User database schema
    │
    ├── routes/
    │   └── users.js           # User API routes
    │
    ├── server.js              # Application entry point
    ├── package.json           # Project dependencies
    ├── .env.example           # Environment configuration sample
    └── README.md

## Installation

1.  Clone the repository:

``` bash
git clone <repository-url>
```

2.  Move into the project directory:

``` bash
cd decodelabs-p3
```

3.  Install dependencies:

``` bash
npm install
```

## Environment Setup

Create a `.env` file from `.env.example`:

``` env
PORT=5000
MONGO_URI=mongodb://localhost:27017/decodelabs_p3
NODE_ENV=development
```

## Running the Project

Start the server:

``` bash
npm start
```

For development mode:

``` bash
npm run dev
```

The server will run on:

    http://localhost:5000

## API Endpoints

### Users

  Method   Endpoint           Description
  -------- ------------------ -------------------
  GET      `/api/users`       Get all users
  GET      `/api/users/:id`   Get user by ID
  POST     `/api/users`       Create a new user
  PUT      `/api/users/:id`   Update user
  DELETE   `/api/users/:id`   Delete user

## Database Design

The User model includes: - Name validation - Email validation - Unique
email constraint - Password field handling - Created and updated
timestamps

## Learning Objectives

This project covers: - Database schema design - Backend and database
connectivity - CRUD implementation - REST API development - Data
validation and security practices

## Author

DecodeLabs Full Stack Development Batch 2026
