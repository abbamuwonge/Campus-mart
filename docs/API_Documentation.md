# CampusMart API Documentation

## 1. Introduction

CampusMart is a student marketplace application that allows students to buy and sell products within and across university communities.

The application uses a RESTful API developed with FastAPI (Python). The API handles communication between the Flutter mobile application and the backend database.

The API supports:

- User registration and authentication.
- User profile management.
- Marketplace categories.
- Product listings and image uploads.
- Searching and filtering marketplace items.
- Saving favourite items.
- Purchase requests and order management.
- Messaging between buyers and sellers.
- Administrator management of categories and listings.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| FastAPI | Backend API framework |
| Python | Backend programming language |
| SQLAlchemy | Database interaction |
| SQLite | Local development database |
| PostgreSQL | Production database |
| JWT | User authentication |
| bcrypt | Password hashing |
| Flutter | Mobile application frontend |

## 3. API Base URL

During local development, the API runs at:

```text
http://127.0.0.1:8000
```

Interactive API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

The production backend is hosted on Render:

```text
https://campus-mart-1-blcn.onrender.com
```

Production interactive documentation:

```text
https://campus-mart-1-blcn.onrender.com/docs
```

The API base URL depends on whether the application is using the local development server or the deployed production server.

## 4. Authentication

CampusMart uses JSON Web Tokens (JWT) to authenticate users.

Users must register and log in before accessing protected API endpoints.

### Authentication process

1. A user creates an account using the registration endpoint.
2. The user logs in using their email and password.
3. The API verifies the login details.
4. The API returns an authentication token.
5. The Flutter application stores the token securely.
6. The token is included in subsequent protected requests.

### Authorization header

Protected requests must include:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

If the token is missing or invalid, the API returns an unauthorized response.

## 5. API Endpoints

The following sections describe the available API endpoint groups.

### 5.1 Authentication Endpoints

These endpoints allow users to register, log in and retrieve their account information.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Creates a new user account. |
| POST | `/auth/login` | Authenticates a user and returns an access token. |
| GET | `/auth/me` | Retrieves the currently authenticated user's information. |

**Registration**

```http
POST /auth/register
```

Purpose: Creates a new CampusMart user account.

**Login**

```http
POST /auth/login
```

Purpose: Verifies the user's login credentials and provides an authentication token.

**Current user**

```http
GET /auth/me
```

Purpose: Retrieves the profile information of the currently authenticated user.

Authentication is required.

### 5.2 User Profile Endpoints

These endpoints allow users to manage their own accounts and marketplace listings.

| Method | Endpoint | Description |
|---|---|---|
| PUT | `/users/me` | Updates the current user's profile. |
| DELETE | `/users/me` | Deletes the current user's account. |
| GET | `/users/me/items` | Retrieves items published by the current user. |

All these endpoints require authentication.

### 5.3 Category Endpoints

Categories help students organise and find marketplace products.

CampusMart provides nine categories:

1. Books
2. Electronics
3. Phones
4. Clothes and Shoes
5. Hostel and Furniture
6. Stationery
7. Food and Snacks
8. Services
9. Other

| Method | Endpoint | Description |
|---|---|---|
| GET | `/categories` | Retrieves all available categories. |
| POST | `/categories` | Creates a new category. |
| PUT | `/categories/{id}` | Updates an existing category. |
| DELETE | `/categories/{id}` | Deletes a category. |

**Access control:** Category management operations are restricted to administrators. Retrieving categories is available to the application.

### 5.4 Marketplace Item Endpoints

These endpoints manage products published by students.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/items` | Retrieves marketplace items. |
| GET | `/items/{id}` | Retrieves details of a specific item. |
| POST | `/items` | Publishes a new marketplace item. |
| PUT | `/items/{id}` | Updates an existing item. |
| PATCH | `/items/{id}/status` | Changes an item's status. |
| DELETE | `/items/{id}` | Deletes an item. |
| POST | `/items/{id}/image` | Uploads an item photo. |
| GET | `/users/me/items` | Retrieves the current user's listings. |

**Retrieve marketplace items**

```http
GET /items
```

The endpoint supports searching, filtering, sorting and pagination.

Available query parameters:

| Parameter | Description |
|---|---|
| `q` | Searches items using keywords. |
| `category_id` | Filters items by category. |
| `min_price` | Sets the minimum price. |
| `max_price` | Sets the maximum price. |
| `condition` | Filters by item condition. |
| `campus` | Filters by campus or university location. |
| `sort` | Controls the sorting order. |
| `page` | Selects the results page. |

Example:

```http
GET /items?q=laptop&min_price=500000&max_price=2000000&page=1
```

**Publish an item**

```http
POST /items
```

Purpose: Allows an authenticated student to publish a new marketplace listing.

**Update an item**

```http
PUT /items/{id}
```

Purpose: Updates the details of an existing listing. Only the item's owner can manage their listing.

**Change item status**

```http
PATCH /items/{id}/status
```

Purpose: Changes the availability status of a listing.

**Delete an item**

```http
DELETE /items/{id}
```

Purpose: Removes a listing from the marketplace.

**Upload an item photo**

```http
POST /items/{id}/image
```

Purpose: Uploads a photo associated with a marketplace listing.

Supported image formats:

- JPG
- PNG
- WEBP

Maximum image size: 5 MB.

### 5.5 Favourite Endpoints

These endpoints allow students to save interesting marketplace items.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/favorites` | Retrieves the user's saved items. |
| POST | `/favorites` | Adds an item to favourites. |
| DELETE | `/favorites/{item_id}` | Removes an item from favourites. |

All favourite operations require authentication.

Each user manages their own saved items.

### 5.6 Order Endpoints

These endpoints handle purchase requests between buyers and sellers.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/orders` | Creates a purchase request. |
| GET | `/orders/mine` | Retrieves purchase requests made by the current user. |
| GET | `/orders/received` | Retrieves purchase requests received by the current user. |
| PATCH | `/orders/{id}/status` | Updates the status of an order. |

**Create an order**

```http
POST /orders
```

Purpose: Allows a buyer to request to purchase an item.

**My orders**

```http
GET /orders/mine
```

Purpose: Retrieves purchase requests made by the authenticated buyer.

**Received orders**

```http
GET /orders/received
```

Purpose: Retrieves purchase requests received by the authenticated seller.

**Update order status**

```http
PATCH /orders/{id}/status
```

Purpose: Allows the appropriate user to update an order's status.

Possible order operations include:

- Accepting a purchase request.
- Rejecting a purchase request.
- Cancelling a pending request.
- Marking an accepted order as completed.

### 5.7 Messaging Endpoints

These endpoints allow buyers and sellers to communicate about marketplace items.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/messages` | Sends a message to another user. |
| GET | `/messages/conversations` | Retrieves the user's conversations. |
| GET | `/messages/thread` | Retrieves messages in a conversation. |

**Send a message**

```http
POST /messages
```

Purpose: Sends a message between two authenticated users.

**Retrieve conversations**

```http
GET /messages/conversations
```

Purpose: Retrieves the conversations belonging to the current user.

**Retrieve a conversation thread**

```http
GET /messages/thread?with_user=USER_ID&item_id=ITEM_ID
```

Purpose: Retrieves messages exchanged with another user, optionally in relation to a particular item.

Authentication is required for all messaging operations.

## 6. HTTP Response Status Codes

The API uses standard HTTP response codes to communicate the result of each request.

| Status Code | Meaning | Description |
|---|---|---|
| 200 | OK | Request completed successfully. |
| 201 | Created | A new resource was successfully created. |
| 400 | Bad Request | The request contains invalid information or violates a validation rule. |
| 401 | Unauthorized | Authentication is missing or invalid. |
| 403 | Forbidden | The user does not have permission to perform the operation. |
| 404 | Not Found | The requested resource does not exist. |

Validation errors are returned as JSON responses.

## 7. Business Rules

The CampusMart API enforces the following business rules:

1. Users must authenticate before accessing protected resources.
2. Passwords are hashed using bcrypt and are never returned in API responses.
3. Users can manage their own profiles and marketplace listings.
4. A buyer cannot request to purchase their own item.
5. Duplicate open purchase requests are not allowed.
6. Accepting a purchase request changes the item status to reserved.
7. Completing an accepted order changes the item status to sold.
8. Rejecting or cancelling a purchase request makes the item available again, where applicable.
9. Only the appropriate buyer or seller can perform permitted order operations.
10. Users can only access their own favourites, orders and conversations.
11. Item photos must use supported image formats and must not exceed 5 MB.
12. Administrative category management is restricted to administrators.

## 8. API Security

The following security measures are implemented:

- JWT-based authentication.
- Password hashing using bcrypt.
- Protected API endpoints.
- User ownership checks.
- Administrator access restrictions.
- Input validation.
- Restricted access to user-specific records.
- Password hashes are never exposed through API responses.

## 9. Testing the API

The CampusMart API can be tested using the interactive Swagger documentation or the provided Postman collection.

### Swagger UI

Start the backend and open:

```text
http://127.0.0.1:8000/docs
```

Swagger allows developers to:

- View available endpoints.
- Inspect request parameters and schemas.
- Submit API requests.
- View response data.
- Test authentication.
- Check response status codes.

### Postman

The project also includes a Postman collection containing requests for testing the API endpoints.

The collection is located at:

```text
backend/postman/CampusMart.postman_collection.json
```

The collection can be imported into Postman to test the backend operations.

## 10. API Architecture

The general communication process is:

```text
Flutter Mobile Application
          |
          | HTTP Requests / JSON
          v
     FastAPI Backend
          |
          | SQLAlchemy
          v
       Database
          |
          v
   API Response (JSON)
          |
          v
Flutter Mobile Application
```

The Flutter application communicates with the FastAPI backend, which processes requests, applies validation and business rules, interacts with the database and returns JSON responses.

## 11. Conclusion

The CampusMart API provides the backend services required by the student marketplace application.

It supports user authentication, profile management, marketplace listings, categories, favourites, orders and messaging.

The API connects the Flutter mobile application to the database and ensures that users can perform marketplace activities through a structured and secure backend system.

---

**Project:** CampusMart – Student Marketplace Application

**Backend Framework:** FastAPI (Python)

**Frontend Framework:** Flutter (Dart)

**API Documentation:** FastAPI Swagger / OpenAPI