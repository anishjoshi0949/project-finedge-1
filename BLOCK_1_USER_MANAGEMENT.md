# User Management System - Block 1 Implementation

## 📋 Overview

This document describes the **User Management System** implementation for the FinEdge API. The system handles the complete user lifecycle including registration, authentication, profile management, and account deletion.

---

## 📁 Project Structure

```
fin-edge/
├── controllers/
│   ├── userController.js          ✅ NEW - User request handlers
│   └── transactionsController.js
├── models/
│   ├── userModel.js               ✅ NEW - User schema & validation
│   └── transactionsModel.js
├── services/
│   └── userService.js             ✅ NEW - User business logic
├── routes/
│   ├── userRoutes.js              ✅ NEW - User endpoints
│   └── transactionsRoute.js
├── middleware/
│   ├── auth.js                    (existing - protect routes)
│   ├── validator.js               (UPDATED - user validation schemas)
│   ├── errorHandler.js
│   └── logger.js
├── data/
│   └── users.json                 ✅ NEW - User data storage
├── app.js                         (UPDATED - added user routes)
├── server.js                      (existing)
└── package.json                   (UPDATED - added bcryptjs)
```

---

## 🚀 Features Implemented

### 1. **User Registration** 
- Create new user accounts
- Password hashing with bcryptjs
- Email uniqueness validation
- Input sanitization and validation

### 2. **User Authentication (Login)**
- Email & password verification
- JWT token generation (24-hour expiration)
- Secure password comparison

### 3. **User Profile Management**
- Retrieve user profile by ID
- Update user name and email
- Profile access control (users can only access their own profile)

### 4. **User Account Deletion**
- Securely delete user accounts
- Authorization checks (users can only delete their own account)

### 5. **Input Validation**
- Name: 2-30 alphanumeric characters
- Email: Valid email format
- Password: 8-30 characters with special characters allowed

---

## 🔌 API Endpoints

### Public Endpoints (No Authentication Required)

#### **POST `/api/v1/users/register`**
Register a new user account.

**Request:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123!@"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john@example.com",
      "createdAt": "2025-01-15T10:30:00Z",
      "updatedAt": "2025-01-15T10:30:00Z"
    }
  }
}
```

---

#### **POST `/api/v1/users/login`**
Authenticate user and receive JWT token.

**Request:**
```json
{
  "email": "john@example.com",
  "password": "SecurePass123!@"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "User logged in successfully",
  "data": {
    "user": {
      "id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john@example.com",
      "createdAt": "2025-01-15T10:30:00Z",
      "updatedAt": "2025-01-15T10:30:00Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### Protected Endpoints (Authentication Required)

> **Authorization Header Required:** `Authorization: Bearer <token>`

#### **GET `/api/v1/users/:id`**
Retrieve user profile.

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john@example.com",
      "createdAt": "2025-01-15T10:30:00Z",
      "updatedAt": "2025-01-15T10:30:00Z"
    }
  }
}
```

---

#### **PUT `/api/v1/users/:id`**
Update user profile.

**Request:**
```json
{
  "name": "John Smith",
  "email": "john.smith@example.com"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "User profile updated successfully",
  "data": {
    "user": {
      "id": "507f1f77bcf86cd799439011",
      "name": "John Smith",
      "email": "john.smith@example.com",
      "createdAt": "2025-01-15T10:30:00Z",
      "updatedAt": "2025-01-15T12:45:00Z"
    }
  }
}
```

---

#### **DELETE `/api/v1/users/:id`**
Delete user account.

**Response (200 OK):**
```json
{
  "success": true,
  "message": "User account deleted successfully",
  "data": {
    "success": true,
    "message": "User account deleted successfully"
  }
}
```

---

#### **GET `/api/v1/users`** (Admin Only)
Retrieve all users in the system.

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": "507f1f77bcf86cd799439011",
        "name": "John Doe",
        "email": "john@example.com",
        "createdAt": "2025-01-15T10:30:00Z",
        "updatedAt": "2025-01-15T10:30:00Z"
      },
      {
        "id": "507f1f77bcf86cd799439012",
        "name": "Jane Smith",
        "email": "jane@example.com",
        "createdAt": "2025-01-15T11:45:00Z",
        "updatedAt": "2025-01-15T11:45:00Z"
      }
    ]
  }
}
```

---

## 🔐 Security Features

### Password Security
- Passwords hashed using bcryptjs (10 salt rounds)
- Passwords never returned in API responses
- Passwords validated with strong pattern requirements

### JWT Authentication
- Tokens expire after 24 hours
- Token extracted from `Authorization: Bearer <token>` header
- Invalid/expired tokens return 401 status

### Authorization
- Users can only access/modify their own profiles
- Admin role can access all user data (extensible)
- Proper HTTP status codes for permission denials (403 Forbidden)

### Input Validation & Sanitization
- Whitelist approach: only expected fields accepted
- Deep sanitization removes HTML, NoSQL injection attempts
- Email uniqueness enforced at database level

---

## 📦 Dependencies

The following dependencies were added/updated in `package.json`:

```json
{
  "bcryptjs": "^2.4.3"    // Password hashing
}
```

**Already included:**
- `express` - API framework
- `mongoose` - MongoDB ODM
- `joi` - Input validation
- `jsonwebtoken` - JWT handling
- `cors` - Cross-Origin Resource Sharing
- `helmet` - Security headers
- `compression` - Response compression

---

## 🧪 Testing the System

### 1. **Install Dependencies**
```bash
npm install
```

### 2. **Set Environment Variables** (`.env` file)
```
MONGODB_URI=mongodb://localhost:27017/finedge
JWT_SECRET=your_jwt_secret_key
PORT=3000
```

### 3. **Start MongoDB**
```bash
mongod
```

### 4. **Start the Server**
```bash
npm start
```

### 5. **Test Endpoints** (using Postman, cURL, or Thunder Client)

**Register:**
```bash
curl -X POST http://localhost:3000/api/v1/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "SecurePass123!@"
  }'
```

**Login:**
```bash
curl -X POST http://localhost:3000/api/v1/users/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "SecurePass123!@"
  }'
```

**Get Profile (replace `<token>` and `<user-id>`):**
```bash
curl -X GET http://localhost:3000/api/v1/users/<user-id> \
  -H "Authorization: Bearer <token>"
```

---

## 📝 File Descriptions

### **[models/userModel.js](models/userModel.js)**
Defines the User schema for MongoDB and validation schemas for requests.
- MongoDB schema with email uniqueness
- Joi validation schemas for register, login, and profile updates

### **[services/userService.js](services/userService.js)**
Business logic layer for user operations.
- `createUser()` - Register new user with password hashing
- `loginUser()` - Authenticate and generate JWT
- `getUserById()` - Fetch user profile
- `updateUserProfile()` - Update user details
- `deleteUser()` - Remove user account
- `generateToken()` - Create JWT tokens
- `formatUserResponse()` - Remove sensitive data from responses

### **[controllers/userController.js](controllers/userController.js)**
HTTP request/response handlers.
- `register()` - POST handler for registration
- `login()` - POST handler for login
- `getProfile()` - GET handler for user profile
- `updateProfile()` - PUT handler for updates
- `deleteAccount()` - DELETE handler for account deletion
- `getAllUsers()` - GET handler for admin listing

### **[routes/userRoutes.js](routes/userRoutes.js)**
Express route definitions and protection.
- Public: `/register`, `/login`
- Protected: `/:id` (GET, PUT, DELETE), `/` (GET all)

### **[data/users.json](data/users.json)**
JSON data file for user storage (currently using MongoDB in production).
Includes sample user data structure.

---

## 🎯 Independence Strategy

The User Management System is designed to work independently:

### Mock Middleware Support
- Uses existing `protect` middleware for JWT verification
- Sanitization and validation middlewares are global
- All business logic encapsulated in `UserService`

### Interface Contracts
- `req.user` object structure defined by JWT payload: `{ id, role }`
- Error handling standardized with `AppError` class
- Consistent response format across all endpoints

### No Dependencies on Other Modules
- User system doesn't depend on transactions or other services
- Can be tested in isolation
- Ready to integrate with other modules later

---

## ✅ Block 1 Completion Checklist

- ✅ `routes/userRoutes.js` - All user endpoints defined
- ✅ `controllers/userController.js` - Request handling logic
- ✅ `services/userService.js` - Business logic implementation
- ✅ `models/userModel.js` - MongoDB schema & validation
- ✅ `data/users.json` - User data storage file
- ✅ Mock middleware stubs - Using existing middleware
- ✅ User registration/creation
- ✅ User authentication/login
- ✅ User profile retrieval and updates
- ✅ User deletion
- ✅ Input validation for user data
- ✅ Password hashing and security
- ✅ JWT token generation
- ✅ Authorization checks

---

## 🔄 Next Steps

1. **Database Setup**: Configure MongoDB connection in `.env`
2. **Testing**: Use Postman/cURL to test all endpoints
3. **Integration**: Connect with Block 2 (if applicable)
4. **Deployment**: Deploy to staging/production environment
5. **Monitoring**: Set up error logging and monitoring

---

## 📞 Support

For issues or questions about the User Management System implementation, refer to the inline code comments in each file or contact the development team.
