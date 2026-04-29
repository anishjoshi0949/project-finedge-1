# 📊 Block 1: User Management - Visual Overview

## 🎯 Quick Reference

### Endpoints at a Glance

```
╔════════════════════════════════════════════════════════════════╗
║                    USER MANAGEMENT ENDPOINTS                   ║
╠════════════════════════════════════════════════════════════════╣
║                                                                ║
║  PUBLIC ROUTES (No Authentication Required)                   ║
║  ─────────────────────────────────────────────────────         ║
║                                                                ║
║  POST   /api/v1/users/register                                ║
║         • Create new user account                             ║
║         • Body: { name, email, password }                     ║
║         • Status: 201 Created                                 ║
║                                                                ║
║  POST   /api/v1/users/login                                   ║
║         • Authenticate user & get JWT token                   ║
║         • Body: { email, password }                           ║
║         • Status: 200 OK                                      ║
║                                                                ║
╠════════════════════════════════════════════════════════════════╣
║                                                                ║
║  PROTECTED ROUTES (Authentication Required)                   ║
║  ─────────────────────────────────────────────────────         ║
║  Authorization: Bearer <JWT_TOKEN>                            ║
║                                                                ║
║  GET    /api/v1/users                                         ║
║         • List all users (admin only)                         ║
║         • Status: 200 OK                                      ║
║                                                                ║
║  GET    /api/v1/users/:id                                     ║
║         • Get user profile                                    ║
║         • Status: 200 OK                                      ║
║                                                                ║
║  PUT    /api/v1/users/:id                                     ║
║         • Update user profile                                 ║
║         • Body: { name?, email? }                             ║
║         • Status: 200 OK                                      ║
║                                                                ║
║  DELETE /api/v1/users/:id                                     ║
║         • Delete user account                                 ║
║         • Status: 200 OK                                      ║
║                                                                ║
╚════════════════════════════════════════════════════════════════╝
```

---

## 🏗️ Application Stack

```
┌─────────────────────────────────────────┐
│          Frontend (Client)              │
│  (Postman, Web App, Mobile App)         │
└────────────┬────────────────────────────┘
             │
             │ HTTP/HTTPS
             ▼
┌─────────────────────────────────────────┐
│      Express.js Web Server              │
│       (Middleware Pipeline)             │
├─────────────────────────────────────────┤
│  • Helmet (Security Headers)            │
│  • CORS (Cross-Origin Access)           │
│  • Compression (Response Gzip)          │
│  • JSON Parser (Request Body)           │
│  • Sanitize (Input Cleaning)            │
│  • Logger (Request Logging)             │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│         Route Layer                     │
│       (userRoutes.js)                   │
├─────────────────────────────────────────┤
│  Public: register, login                │
│  Protected: CRUD operations             │
│  Validation & Auth Middleware           │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│      Controller Layer                   │
│     (userController.js)                 │
├─────────────────────────────────────────┤
│  Request Handlers:                      │
│  • register()                           │
│  • login()                              │
│  • getProfile()                         │
│  • updateProfile()                      │
│  • deleteAccount()                      │
│  • getAllUsers()                        │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│      Service Layer                      │
│      (userService.js)                   │
├─────────────────────────────────────────┤
│  Business Logic:                        │
│  • createUser()                         │
│  • loginUser()                          │
│  • getUserById()                        │
│  • updateUserProfile()                  │
│  • deleteUser()                         │
│  • Password Hashing (bcryptjs)          │
│  • JWT Generation                       │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│       Model Layer                       │
│      (userModel.js)                     │
├─────────────────────────────────────────┤
│  MongoDB Schema:                        │
│  • name (String)                        │
│  • email (String, unique)               │
│  • password (String, hashed)            │
│  • timestamps                           │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│      Database Layer                     │
│      (MongoDB + Mongoose)               │
├─────────────────────────────────────────┤
│  Collections:                           │
│  • users (Block 1)                      │
│  • transactions (Block 2)               │
│  • (extensible)                         │
└─────────────────────────────────────────┘
```

---

## 🔄 Request/Response Flow

### Registration Flow

```
User Request
    │
    ├─ Method: POST
    ├─ URL: /api/v1/users/register
    ├─ Body: {
    │    "name": "John Doe",
    │    "email": "john@example.com",
    │    "password": "SecurePass123!@"
    │  }
    │
    ▼
Middleware Chain
    │
    ├─ Sanitize (removes XSS, injections)
    ├─ Validate (checks schema with Joi)
    │
    ▼
userController.register()
    │
    ├─ Calls userService.createUser()
    │
    ▼
userService.createUser()
    │
    ├─ Check email uniqueness
    ├─ Hash password (bcryptjs, 10 rounds)
    ├─ Save to MongoDB
    │
    ▼
User Created in Database
    │
    ├─ _id: ObjectId
    ├─ name: "John Doe"
    ├─ email: "john@example.com"
    ├─ password: $2b$10$...
    ├─ createdAt: 2025-01-15...
    ├─ updatedAt: 2025-01-15...
    │
    ▼
Response (201 Created)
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

### Login & Token Generation Flow

```
User Request
    │
    ├─ Method: POST
    ├─ URL: /api/v1/users/login
    ├─ Body: {
    │    "email": "john@example.com",
    │    "password": "SecurePass123!@"
    │  }
    │
    ▼
Middleware Chain
    │
    ├─ Sanitize
    ├─ Validate
    │
    ▼
userController.login()
    │
    ├─ Calls userService.loginUser()
    │
    ▼
userService.loginUser()
    │
    ├─ Find user by email in MongoDB
    ├─ Compare password (bcryptjs.compare)
    │  │
    │  └─ Stored: $2b$10$ABCDEFGHIJKLMNOPQRSTUVWXYZabcdef
    │     Input: SecurePass123!@
    │     Match? ✓ YES
    │
    ├─ Generate JWT Token
    │  │
    │  ├─ Header: { alg: "HS256", typ: "JWT" }
    │  ├─ Payload: { id: "507f...", iat: 1705..., exp: 1705... }
    │  ├─ Signature: HMACSHA256(header.payload, JWT_SECRET)
    │  │
    │  └─ Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
    │
    ▼
Response (200 OK)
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
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjUwN2YxZjc3Ympmg..."
      }
    }
```

### Protected Endpoint Flow

```
User Request
    │
    ├─ Method: GET
    ├─ URL: /api/v1/users/507f1f77bcf86cd799439011
    ├─ Headers: {
    │    "Authorization": "Bearer eyJhbGciOiJIUzI1NiI..."
    │  }
    │
    ▼
Middleware Chain
    │
    ├─ Sanitize
    │
    ├─ protect() Middleware
    │  │
    │  ├─ Extract token from Authorization header
    │  ├─ Verify token signature (using JWT_SECRET)
    │  ├─ Check token expiration
    │  ├─ Decode payload: { id: "507f...", iat, exp }
    │  ├─ Attach to request: req.user = { id: "507f..." }
    │  │
    │  └─ Token valid ✓ → continue
    │
    ▼
userController.getProfile()
    │
    ├─ Check authorization
    │  │
    │  ├─ req.user.id == req.params.id?
    │  └─ ✓ YES → allowed
    │
    ├─ Calls userService.getUserById()
    │
    ▼
userService.getUserById()
    │
    ├─ Query MongoDB: User.findById(userId)
    │
    ▼
Response (200 OK)
    {
      "success": true,
      "data": {
        "user": { ... }
      }
    }
```

---

## 📋 File Organization

```
fin-edge/
│
├─ 📄 Core Application Files
│  ├─ app.js                 ← Express app with all middleware
│  ├─ server.js              ← Server startup & DB connection
│  └─ package.json           ← Dependencies (bcryptjs added)
│
├─ 🛣️ Routes
│  ├─ routes/userRoutes.js   ✨ User endpoints
│  └─ routes/transactionsRoute.js
│
├─ 🎮 Controllers
│  ├─ controllers/userController.js    ✨ HTTP handlers
│  └─ controllers/transactionsController.js
│
├─ ⚙️ Services
│  └─ services/userService.js    ✨ Business logic
│
├─ 📊 Models
│  ├─ models/userModel.js        ✨ Schema & validation
│  └─ models/transactionsModel.js
│
├─ 🔐 Middleware
│  ├─ middleware/auth.js         ← JWT verification
│  ├─ middleware/validator.js    ← Joi validation (updated)
│  ├─ middleware/errorHandler.js ← Error handling
│  └─ middleware/logger.js       ← Request logging
│
├─ 💾 Data
│  └─ data/users.json    ✨ User storage file
│
├─ 📚 Documentation
│  ├─ BLOCK_1_USER_MANAGEMENT.md     ✨ Full API docs
│  ├─ BLOCK_1_SUMMARY.md             ✨ Quick summary
│  ├─ SETUP_GUIDE.md                 ✨ Setup instructions
│  ├─ ARCHITECTURE.md                ✨ System design
│  ├─ IMPLEMENTATION_CHECKLIST.md    ✨ Verification
│  └─ POSTMAN_USER_API.json          ✨ API collection
│
└─ 📦 Dependencies
   └─ node_modules/
      ├─ express
      ├─ mongoose
      ├─ bcryptjs            ← Added for password hashing
      ├─ jsonwebtoken
      ├─ joi
      ├─ cors
      ├─ helmet
      └─ ... (other packages)
```

---

## 🔒 Security Architecture

```
┌────────────────────────────────────────────────────┐
│            SECURITY LAYERS                         │
├────────────────────────────────────────────────────┤
│                                                    │
│  Layer 1: Network Security                        │
│  ──────────────────────────────                    │
│  • Helmet.js (security headers)                    │
│  • CORS (cross-origin control)                     │
│  • HTTPS ready (in production)                     │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│  Layer 2: Input Security                          │
│  ──────────────────────────────                    │
│  • Deep sanitization (XSS prevention)              │
│  • HTML tag stripping                              │
│  • NoSQL injection prevention                      │
│  • Special character removal                       │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│  Layer 3: Validation                              │
│  ──────────────────────────────                    │
│  • Joi schema validation                           │
│  • Whitelist approach (unknown fields removed)     │
│  • Email format verification                       │
│  • Password complexity check                       │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│  Layer 4: Authentication                          │
│  ──────────────────────────────                    │
│  • JWT token generation                            │
│  • 24-hour token expiration                        │
│  • Token signature verification                    │
│  • Bearer token extraction                         │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│  Layer 5: Authorization                           │
│  ──────────────────────────────                    │
│  • User identity verification (JWT payload)        │
│  • Resource ownership checks                       │
│  • Role-based access control (admin)               │
│  • 403 Forbidden for unauthorized access           │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│  Layer 6: Password Security                       │
│  ──────────────────────────────                    │
│  • bcryptjs hashing (10 salt rounds)               │
│  • Secure comparison (bcryptjs.compare)            │
│  • No password reversal possible                   │
│  • Password not returned in responses              │
│  • select: false in schema                         │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│  Layer 7: Database Security                       │
│  ──────────────────────────────                    │
│  • Email uniqueness enforced (MongoDB)             │
│  • Password field excluded from queries            │
│  • Mongoose schema validation                      │
│  • Timestamps for audit trail                      │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│  Layer 8: Error Handling                          │
│  ──────────────────────────────                    │
│  • Generic error messages (no info leaks)          │
│  • Proper HTTP status codes                        │
│  • Error logging (for admin)                       │
│  • Stack traces hidden in production               │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## 🚀 Development Workflow

```
1. Setup Phase
   │
   ├─ npm install               (Install dependencies)
   ├─ Configure .env            (MongoDB URI, JWT_SECRET)
   ├─ Start MongoDB             (mongod)
   └─ Start server              (npm start)

2. Development Phase
   │
   ├─ Create user (register)
   ├─ Authenticate (login)
   ├─ Access protected routes (with JWT)
   ├─ Update profile
   └─ Delete account

3. Testing Phase
   │
   ├─ Unit tests                (service layer)
   ├─ Integration tests         (routes + database)
   ├─ API tests                 (Postman collection)
   └─ Security tests            (input validation)

4. Deployment Phase
   │
   ├─ Update environment        (.env for production)
   ├─ Run migrations            (if needed)
   ├─ Enable HTTPS              (production)
   └─ Monitor errors            (logging/Sentry)
```

---

## 📈 Performance Considerations

```
Optimization Points:
├─ Password Hashing: 10 salt rounds (~100-200ms)
├─ JWT Token: Signed once per login
├─ Queries: Indexed on email field
├─ Compression: All responses gzip compressed
├─ Caching: (Ready for Redis integration)
└─ Rate Limiting: (Ready for implementation)
```

---

## ✨ Key Takeaways

| Feature | Implementation | Status |
|---------|----------------|--------|
| **User Registration** | Full lifecycle | ✅ Complete |
| **Password Security** | bcryptjs (10 rounds) | ✅ Secure |
| **Authentication** | JWT tokens (24h expiry) | ✅ Complete |
| **Authorization** | Role-based checks | ✅ Complete |
| **Input Validation** | Joi schemas | ✅ Complete |
| **Sanitization** | Deep XSS/injection prevention | ✅ Complete |
| **Error Handling** | Comprehensive with AppError | ✅ Complete |
| **API Documentation** | 1000+ lines | ✅ Complete |
| **Testing Resources** | Postman + cURL guides | ✅ Complete |
| **Production Ready** | Security & best practices | ✅ Ready |

---

**🎉 Block 1 Implementation Complete!**
