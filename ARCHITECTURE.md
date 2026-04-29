# User Management System Architecture

## Component Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT (Postman, Web, Mobile)            │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      GLOBAL MIDDLEWARE                           │
├─────────────────────────────────────────────────────────────────┤
│  • Helmet (Security Headers)                                    │
│  • CORS (Cross-Origin)                                          │
│  • Compression (Response Compression)                           │
│  • Express JSON Parser (Body Parsing)                           │
│  • Sanitize (XSS & Injection Prevention)                        │
│  • Logger (Request Logging)                                     │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       ROUTER LAYER (Routes)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  POST /api/v1/users/register  ──► Validation Middleware         │
│  POST /api/v1/users/login     ──► Validation Middleware         │
│  GET  /api/v1/users           ──► Auth Middleware               │
│  GET  /api/v1/users/:id       ──► Auth Middleware               │
│  PUT  /api/v1/users/:id       ──► Auth + Validation Middleware  │
│  DELETE /api/v1/users/:id     ──► Auth Middleware               │
│                                                                   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  CONTROLLER LAYER (UserController)               │
├─────────────────────────────────────────────────────────────────┤
│  Static Methods:                                                 │
│  • register(req, res, next)                                      │
│  • login(req, res, next)                                         │
│  • getProfile(req, res, next)                                    │
│  • updateProfile(req, res, next)                                 │
│  • deleteAccount(req, res, next)                                 │
│  • getAllUsers(req, res, next)                                   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   SERVICE LAYER (UserService)                    │
├─────────────────────────────────────────────────────────────────┤
│  Static Methods:                                                 │
│  • createUser(userData)                                          │
│  • loginUser(email, password)                                    │
│  • getUserById(userId)                                           │
│  • updateUserProfile(userId, updateData)                         │
│  • deleteUser(userId)                                            │
│  • getAllUsers()                                                 │
│  • generateToken(userId)                                         │
│  • formatUserResponse(user)                                      │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    MODEL LAYER (User Model)                      │
├─────────────────────────────────────────────────────────────────┤
│  MongoDB Schema:                                                 │
│  • name (String, required)                                       │
│  • email (String, unique, required)                              │
│  • password (String, required, select: false)                    │
│  • createdAt (Timestamp)                                         │
│  • updatedAt (Timestamp)                                         │
│                                                                   │
│  Validation Schemas (Joi):                                       │
│  • register: name, email, password                               │
│  • login: email, password                                        │
│  • updateProfile: name (optional), email (optional)              │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DATABASE (MongoDB)                            │
├─────────────────────────────────────────────────────────────────┤
│  Collection: users                                               │
│  • Stores user documents with _id, name, email, password         │
│  • Automatic timestamps (createdAt, updatedAt)                   │
│  • Email uniqueness enforced at DB level                         │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow - Registration

```
POST /api/v1/users/register
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123!@"
}
                    │
                    ▼
          ┌─────────────────────┐
          │  Sanitize Input     │  (Remove XSS, injection attempts)
          └─────────────────────┘
                    │
                    ▼
          ┌─────────────────────┐
          │  Validate Input     │  (Joi Schema: name, email, password)
          └─────────────────────┘
                    │
                    ▼
      ┌───────────────────────────────┐
      │  UserController.register()    │
      └───────────────────────────────┘
                    │
                    ▼
      ┌───────────────────────────────┐
      │  UserService.createUser()     │
      │  1. Check email uniqueness    │
      │  2. Hash password (bcryptjs)  │
      │  3. Save to MongoDB           │
      │  4. Format response           │
      └───────────────────────────────┘
                    │
                    ▼
         Response 201 Created
         {
           "success": true,
           "data": { "user": {...} }
         }
```

## Data Flow - Login with JWT

```
POST /api/v1/users/login
{
  "email": "john@example.com",
  "password": "SecurePass123!@"
}
                    │
                    ▼
          ┌─────────────────────┐
          │  Sanitize Input     │
          └─────────────────────┘
                    │
                    ▼
          ┌─────────────────────┐
          │  Validate Input     │  (Joi Schema: email, password)
          └─────────────────────┘
                    │
                    ▼
      ┌───────────────────────────────┐
      │  UserController.login()       │
      └───────────────────────────────┘
                    │
                    ▼
      ┌───────────────────────────────┐
      │  UserService.loginUser()      │
      │  1. Find user by email        │
      │  2. Compare password (bcrypt) │
      │  3. Generate JWT token        │
      │  4. Return user & token       │
      └───────────────────────────────┘
                    │
                    ▼
         Response 200 OK
         {
           "success": true,
           "data": {
             "user": {...},
             "token": "eyJhbGc..." 
           }
         }
```

## Protected Endpoint Flow

```
GET /api/v1/users/507f1f77bcf86cd799439011
Headers: { Authorization: "Bearer eyJhbGc..." }
                    │
                    ▼
          ┌─────────────────────┐
          │  Sanitize Input     │
          └─────────────────────┘
                    │
                    ▼
      ┌───────────────────────────────┐
      │  protect() Middleware         │
      │  1. Extract token from header │
      │  2. Verify JWT signature      │
      │  3. Decode token payload      │
      │  4. Attach req.user = {...}   │
      │  5. Call next()               │
      └───────────────────────────────┘
                    │
                    ▼
      ┌───────────────────────────────┐
      │  Validation Middleware        │  (if needed)
      └───────────────────────────────┘
                    │
                    ▼
      ┌───────────────────────────────┐
      │  Controller Handler           │
      │  • Check authorization        │
      │  • Fetch data from service    │
      │  • Return response            │
      └───────────────────────────────┘
```

## Error Handling Flow

```
Any Endpoint
                    │
                    ▼
          ┌─────────────────────┐
          │  Error Occurs       │
          │  (Validation Error, │
          │   Auth Error, etc)  │
          └─────────────────────┘
                    │
                    ▼
      ┌───────────────────────────────┐
      │  next(error) Called           │
      │  (Pass to error handler)      │
      └───────────────────────────────┘
                    │
                    ▼
      ┌───────────────────────────────┐
      │  errorHandler Middleware      │
      │  1. Check if AppError         │
      │  2. Extract status code       │
      │  3. Format error response     │
      │  4. Send HTTP response        │
      └───────────────────────────────┘
                    │
                    ▼
         Response with Error
         {
           "success": false,
           "error": "Error message"
         }
```

## Password Security Flow

```
User Input: "SecurePass123!@"
                    │
                    ▼
    ┌────────────────────────────────┐
    │  Validation                     │
    │  Pattern: ^[a-zA-Z0-9@#$%^&+=]{8,30}$
    │  ✓ 8-30 characters             │
    │  ✓ Alphanumeric + special      │
    └────────────────────────────────┘
                    │
                    ▼
    ┌────────────────────────────────┐
    │  bcryptjs.hash()               │
    │  • Salt Rounds: 10             │
    │  • Algorithm: Blowfish         │
    │  • Time: ~100-200ms            │
    └────────────────────────────────┘
                    │
                    ▼
Hashed: $2b$10$ABCDEFGHIJKLMNOPQRSTUVWXYZabcdef...
                    │
                    ▼
    ┌────────────────────────────────┐
    │  Stored in MongoDB              │
    │  (Not accessible in responses)  │
    └────────────────────────────────┘


During Login:
User Input: "SecurePass123!@"
Stored Hash: $2b$10$ABCDEFGHIJKLMNOPQRSTUVWXYZabcdef...
                    │
                    ▼
    ┌────────────────────────────────┐
    │  bcryptjs.compare()             │
    │  • Compares input with hash     │
    │  • Returns true/false           │
    │  • Time: ~100-200ms             │
    └────────────────────────────────┘
```

## JWT Token Structure

```
Header
┌────────────────────┐
│ {                  │
│   "alg": "HS256",  │
│   "typ": "JWT"     │
│ }                  │
└────────────────────┘

Payload
┌────────────────────┐
│ {                  │
│   "id": "507f1f...",
│   "iat": 1705...., │
│   "exp": 1705...., │
│ }                  │
└────────────────────┘

Signature
┌────────────────────┐
│ HMACSHA256(        │
│   header.payload,  │
│   JWT_SECRET       │
│ )                  │
└────────────────────┘

Result: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjUwN2YxZjc3Ympmg...
```

## Database Schema

```
┌─────────────────────────────────────────────┐
│              users Collection               │
├─────────────────────────────────────────────┤
│                                              │
│  {                                           │
│    "_id": ObjectId("507f1f77bcf86cd..."),  │
│    "name": "John Doe",                      │
│    "email": "john@example.com",             │
│    "password": "$2b$10$ABCDEFGHIJKLMNOPQRS│
│                   TUVWXYZ...",              │
│    "createdAt": ISODate("2025-01-15T..."), │
│    "updatedAt": ISODate("2025-01-15T..."), │
│    "__v": 0                                 │
│  }                                           │
│                                              │
│  Indexes:                                    │
│  • email (unique)                            │
│  • _id (primary key)                         │
│  • createdAt, updatedAt (for sorting)       │
│                                              │
└─────────────────────────────────────────────┘
```
