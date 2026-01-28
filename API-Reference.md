# API Reference

Complete reference for all REST API endpoints in the fullstack template.

## 📡 Base URL

```
Development: http://localhost:3001/api/v1
Production: https://your-domain.com/api/v1
```

## 🔐 Authentication

Currently, authentication is not implemented. This template is ready for JWT-based authentication.

**Future Authentication Header:**
```http
Authorization: Bearer <your_jwt_token>
```

## 📊 Response Format

### Success Response

```json
{
  "status": "success",
  "statusCode": 200,
  "message": "Operation completed successfully",
  "data": {
    // Response data
  },
  "meta": {
    // Optional metadata (snake_case)
    "user_id": "uuid",
    "created_at": "2026-01-28T10:00:00.000Z",
    "total": 100,
    "page": 1,
    "limit": 10,
    "total_pages": 10,
    "has_next": true,
    "has_previous": false
  },
  "timestamp": "2026-01-28T10:00:00.000Z",
  "path": "/api/v1/users"
}
```

### Error Response

```json
{
  "status": "error",
  "statusCode": 400,
  "message": "Error description",
  "errors": ["Detailed error 1", "Detailed error 2"],
  "timestamp": "2026-01-28T10:00:00.000Z",
  "path": "/api/v1/users"
}
```

## 🏥 Health Check

### GET /

Check if the API is running.

**Request:**
```http
GET / HTTP/1.1
Host: localhost:3001
```

**Response (200 OK):**
```json
{
  "status": "success",
  "statusCode": 200,
  "message": "API is running!",
  "data": {
    "service": "Fullstack NestJS + Next.js + PostgreSQL API",
    "version": "1.0.0",
    "uptime": 12345.67
  },
  "timestamp": "2026-01-28T10:00:00.000Z",
  "path": "/"
}
```

## 👥 Users API

### Create User

**POST** `/api/v1/users`

Create a new user in the system.

**Request Body:**
```json
{
  "email": "john.doe@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "password": "SecurePass123!"
}
```

**Validation Rules:**
- `email`: Valid email format, unique
- `firstName`: String, 2-50 characters
- `lastName`: String, 2-50 characters
- `password`: String, minimum 8 characters

**Success Response (201 Created):**
```json
{
  "status": "success",
  "statusCode": 201,
  "message": "User created successfully",
  "data": {
    "id": "6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe",
    "email": "john.doe@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "isActive": true,
    "createdAt": "2026-01-28T10:23:22.983Z",
    "updatedAt": "2026-01-28T10:23:22.983Z"
  },
  "meta": {
    "user_id": "6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe",
    "created_at": "2026-01-28T10:23:22.983Z"
  },
  "timestamp": "2026-01-28T10:23:22.997Z",
  "path": "/api/v1/users"
}
```

**Error Responses:**

**400 Bad Request** (Validation Error):
```json
{
  "status": "error",
  "statusCode": 400,
  "message": "Validation failed",
  "errors": [
    "email must be an email",
    "password must be longer than or equal to 8 characters"
  ],
  "timestamp": "2026-01-28T10:23:22.997Z",
  "path": "/api/v1/users"
}
```

**409 Conflict** (Email exists):
```json
{
  "status": "error",
  "statusCode": 409,
  "message": "User with this email already exists",
  "timestamp": "2026-01-28T10:23:22.997Z",
  "path": "/api/v1/users"
}
```

**cURL Example:**
```bash
curl -X POST http://localhost:3001/api/v1/users \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "password": "SecurePass123!"
  }'
```

---

### Get All Users

**GET** `/api/v1/users?page={page}&limit={limit}`

Retrieve paginated list of users.

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10, max: 100)

**Request:**
```http
GET /api/v1/users?page=1&limit=10 HTTP/1.1
Host: localhost:3001
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "statusCode": 200,
  "message": "Users fetched successfully",
  "data": [
    {
      "id": "6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe",
      "email": "john.doe@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "isActive": true,
      "createdAt": "2026-01-28T10:23:22.983Z",
      "updatedAt": "2026-01-28T10:23:22.983Z"
    },
    {
      "id": "7ee0db3b-5b0g-5266-be45-5dg7b686fcgf",
      "email": "jane.smith@example.com",
      "firstName": "Jane",
      "lastName": "Smith",
      "isActive": true,
      "createdAt": "2026-01-27T09:15:10.123Z",
      "updatedAt": "2026-01-27T09:15:10.123Z"
    }
  ],
  "meta": {
    "total": 25,
    "count": 10,
    "page": 1,
    "limit": 10,
    "total_pages": 3,
    "has_next": true,
    "has_previous": false
  },
  "timestamp": "2026-01-28T10:28:36.014Z",
  "path": "/api/v1/users"
}
```

**cURL Example:**
```bash
curl -X GET "http://localhost:3001/api/v1/users?page=1&limit=10"
```

---

### Get User by ID

**GET** `/api/v1/users/{id}`

Retrieve a specific user by UUID.

**Path Parameters:**
- `id`: User UUID

**Request:**
```http
GET /api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe HTTP/1.1
Host: localhost:3001
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "statusCode": 200,
  "message": "User fetched successfully",
  "data": {
    "id": "6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe",
    "email": "john.doe@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "isActive": true,
    "createdAt": "2026-01-28T10:23:22.983Z",
    "updatedAt": "2026-01-28T10:23:22.983Z"
  },
  "meta": {
    "user_id": "6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe"
  },
  "timestamp": "2026-01-28T10:30:45.123Z",
  "path": "/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe"
}
```

**Error Response (404 Not Found):**
```json
{
  "status": "error",
  "statusCode": 404,
  "message": "User with ID 6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe not found",
  "timestamp": "2026-01-28T10:30:45.123Z",
  "path": "/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe"
}
```

**cURL Example:**
```bash
curl -X GET http://localhost:3001/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe
```

---

### Update User

**PATCH** `/api/v1/users/{id}`

Update an existing user's information.

**Path Parameters:**
- `id`: User UUID

**Request Body (all fields optional):**
```json
{
  "firstName": "Jonathan",
  "lastName": "Doe",
  "isActive": false
}
```

**Validation Rules:**
- `firstName` (optional): String, 2-50 characters
- `lastName` (optional): String, 2-50 characters
- `isActive` (optional): Boolean

**Success Response (200 OK):**
```json
{
  "status": "success",
  "statusCode": 200,
  "message": "User updated successfully",
  "data": {
    "id": "6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe",
    "email": "john.doe@example.com",
    "firstName": "Jonathan",
    "lastName": "Doe",
    "isActive": false,
    "createdAt": "2026-01-28T10:23:22.983Z",
    "updatedAt": "2026-01-28T10:35:12.456Z"
  },
  "meta": {
    "user_id": "6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe",
    "updated_at": "2026-01-28T10:35:12.456Z"
  },
  "timestamp": "2026-01-28T10:35:12.456Z",
  "path": "/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe"
}
```

**Error Response (404 Not Found):**
```json
{
  "status": "error",
  "statusCode": 404,
  "message": "User with ID 6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe not found",
  "timestamp": "2026-01-28T10:35:12.456Z",
  "path": "/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe"
}
```

**cURL Example:**
```bash
curl -X PATCH http://localhost:3001/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Jonathan",
    "isActive": false
  }'
```

---

### Delete User

**DELETE** `/api/v1/users/{id}`

Delete a user from the system.

**Path Parameters:**
- `id`: User UUID

**Request:**
```http
DELETE /api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe HTTP/1.1
Host: localhost:3001
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "statusCode": 200,
  "message": "User deleted successfully",
  "data": null,
  "meta": {
    "deleted_user_id": "6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe",
    "deleted_at": "2026-01-28T10:40:23.789Z"
  },
  "timestamp": "2026-01-28T10:40:23.789Z",
  "path": "/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe"
}
```

**Error Response (404 Not Found):**
```json
{
  "status": "error",
  "statusCode": 404,
  "message": "User with ID 6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe not found",
  "timestamp": "2026-01-28T10:40:23.789Z",
  "path": "/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe"
}
```

**cURL Example:**
```bash
curl -X DELETE http://localhost:3001/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe
```

## 📄 HTTP Status Codes

| Code | Description | Usage |
|------|-------------|-------|
| 200  | OK | Successful GET, PATCH, DELETE |
| 201  | Created | Successful POST (resource created) |
| 400  | Bad Request | Validation error, malformed request |
| 401  | Unauthorized | Missing or invalid authentication |
| 403  | Forbidden | Authenticated but not authorized |
| 404  | Not Found | Resource not found |
| 409  | Conflict | Resource already exists (duplicate) |
| 422  | Unprocessable Entity | Semantic validation error |
| 500  | Internal Server Error | Unexpected server error |

## 🔍 Swagger Documentation

Interactive API documentation available at:

```
http://localhost:3001/api/docs
```

**Features:**
- Try out API endpoints directly
- View request/response schemas
- See example requests/responses
- Download OpenAPI spec

## 📝 Rate Limiting

Currently not implemented. When implemented:

- **Rate Limit**: 100 requests per 15 minutes
- **Headers**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

## 🧪 Testing APIs

### Postman Collection

Create a Postman collection with these variables:

```json
{
  "baseUrl": "http://localhost:3001/api/v1",
  "userId": "6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe"
}
```

### HTTPie Examples

```bash
# Create user
http POST localhost:3001/api/v1/users \
  email=john@example.com \
  firstName=John \
  lastName=Doe \
  password=SecurePass123!

# Get all users
http GET localhost:3001/api/v1/users page==1 limit==10

# Get user by ID
http GET localhost:3001/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe

# Update user
http PATCH localhost:3001/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe \
  firstName=Jonathan

# Delete user
http DELETE localhost:3001/api/v1/users/6dd9ca2a-4a9f-4155-ad34-4cf6a575eebe
```

## 🔒 Future Endpoints

### Authentication (Coming Soon)

**POST** `/api/v1/auth/register`
**POST** `/api/v1/auth/login`
**POST** `/api/v1/auth/logout`
**POST** `/api/v1/auth/refresh`
**GET** `/api/v1/auth/me`

### Password Management (Coming Soon)

**POST** `/api/v1/auth/forgot-password`
**POST** `/api/v1/auth/reset-password`
**PATCH** `/api/v1/auth/change-password`

## 🔗 Related Documentation

- [Getting Started](Getting-Started) - Setup guide
- [Backend Documentation](Backend-Documentation) - NestJS implementation
- [Frontend Documentation](Frontend-Documentation) - API client usage
- [Testing Guide](Testing-Guide) - API testing

---

**Last Updated**: January 28, 2026  
**API Version**: 1.0.0  
**Base URL**: http://localhost:3001/api/v1