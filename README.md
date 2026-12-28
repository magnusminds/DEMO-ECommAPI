# E-commerce REST API: ASP.NET Core 8, MongoDB and Angular 17

A sample e-commerce application showing the repository pattern in an ASP.NET Core 8 Web API backed by MongoDB, with an Angular 17 front end for adding and listing products and users.

```mermaid
flowchart LR
    A[Angular 17 client] -->|HTTP JSON| C[ASP.NET Core controllers]
    C --> R[Services and repositories]
    R --> M[(MongoDB)]
```

## Table of Contents

- [Overview](#overview)
- [Technologies](#technologies)  
  - [Prerequisites](#prerequisites) 
- [API Endpoints](#api-endpoints)
  - [Products](#products)
    - [POST /products](#post-products)
    - [GET /products](#get-products)
  - [Users](#users)
    - [POST /users](#post-users)
    - [GET /users](#get-users)
- [Configuration](#configuration)
- [MongoDB Context](#mongodb-context)
- [Repository Pattern](#repository-pattern) 

## Overview

The **ECOMM API** allows you to manage products and users in a MongoDB database. The project follows best practices by using the **Repository pattern** for separating the data access layer and making the code more testable and maintainable.

## Technologies

- ASP.NET Core
- MongoDB
- Repository Pattern
- Dependency Injection
 

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [MongoDB](https://www.mongodb.com/try/download/community)


## API Endpoints

### Products

#### POST /products

- **Description:** Adds a new product to the inventory.
- **Request URL:** `/products`
- **Method:** `POST`
- **Request Body:**
```json
 { 
    "createdDate": "2024-10-07T11:24:30.991Z",
    "productName": "Boke",
    "description": "MY BIke old 10 years",
    "price": 1500,
    "availableQuantity": "1"
  } 
```

#### GET /products

- **Description:** Retrieves a list of all products.
- **Request URL:** `/products`
- **Method:** `GET` 
```json
[
  {
    "id": "XXXXXXXXXXXXXX",
    "createdDate": "2024-10-07T11:24:30.991Z",
    "productName": "Boke",
    "description": "MY BIke old 10 years",
    "price": 1500,
    "availableQuantity": "1"
  }
]
```


#### POST /Users

- **Description:** Adds a new users.
- **Request URL:** `/users`
- **Method:** `POST`
- **Request Body:**
```json
{
    "createdDate": "2024-10-07T11:23:37.080Z",
    "firstName": "John",
    "lastName": "doe",
    "email": "john.doe@example.com",
    "contactNo": "9876543210"
}
```

#### GET /Users

- **Description:** Retrieves a list of all users.
- **Request URL:** `/users`
- **Method:** `GET` 
```json
 [
  {
    "id": "XXXXXXXXXXXX",
    "createdDate": "2024-10-07T11:23:37.080Z",
    "firstName": "John",
    "lastName": "doe",
    "email": "john.doe@example.com",
    "contactNo": "9876543210"
  }
]
```


## Configuration
Make sure you update your appsettings.json file with the correct MongoDB connection string and database name.

```json
 {
  "ConnectionStrings": {
    "MongoDb": "your_mongodb_connection_string",
    "DatabaseName": "your_database_name"
  }
}
```

### MongoDB Context
The MongoDbContext class is responsible for managing the connection to the MongoDB database.  

### Repository Pattern
This project uses the Repository pattern to separate business logic from data access logic.

## Run locally

Set your connection string without committing it:

```bash
dotnet user-secrets init --project ECommAPI
dotnet user-secrets set "ConnectionStrings:MongoDb" "your_mongodb_connection_string" --project ECommAPI
dotnet run --project ECommAPI --launch-profile https
```

Swagger UI is at `/swagger` in Development. In a second terminal, start the client:

```bash
cd EComm-Frontend
npm install
npm start
```

The client calls `https://localhost:7271/` (set in `src/app/service/base/base.service.ts`).

## Before production use

This is a demo: it has no authentication and its CORS policy allows any origin.

## About MagnusMinds

Built by [MagnusMinds IT Solution](https://github.com/magnusminds), a software engineering company working with .NET, Azure, AI and cloud technologies.

[.NET Core development services](https://www.magnusminds.net/dot-net-core-development-services-company) · [Angular development](https://www.magnusminds.net/angular-development) · [REST API development](https://www.magnusminds.net/rest-api-development-services-company) · [Case studies](https://www.magnusminds.net/case-studies) · [Contact us](https://www.magnusminds.net/contact-us)
