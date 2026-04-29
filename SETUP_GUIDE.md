# FinEdge API - Setup & Configuration Guide

## 📋 Prerequisites

- **Node.js** v14+ installed
- **MongoDB** installed and running
- **npm** or **yarn** package manager
- **Postman** or **cURL** for API testing

---

## 🚀 Quick Start

### 1. Install Dependencies

```bash
cd /home/fm/Downloads/fin-edge
npm install
```

This installs all required packages including:
- express
- mongoose
- bcryptjs
- jsonwebtoken
- joi
- cors
- helmet
- compression

### 2. Configure Environment Variables

Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Database Configuration
MONGODB_URI=mongodb://localhost:27017/finedge

# JWT Configuration
JWT_SECRET=your_very_secret_jwt_key_change_this_in_production

# API Configuration
API_VERSION=v1
API_BASE_URL=http://localhost:3000
```

**⚠️ Security Note:** Never commit `.env` file to version control. Update `JWT_SECRET` to a strong, random string in production.

### 3. Start MongoDB

**On Linux/Mac:**
```bash
mongod
```

**On Windows:**
```bash
mongod --dbpath "C:\Program Files\MongoDB\Server\<version>\data"
```

**Or use MongoDB Atlas (Cloud):**
Replace `MONGODB_URI` with your Atlas connection string:
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/finedge?retryWrites=true&w=majority
```

### 4. Start the Server

```bash
npm start
```

Expected output:
```
✅ MongoDB connected
🚀 Server running at http://localhost:3000
```

### 5. Verify API is Running

```bash
curl http://localhost:3000/
```

Response:
```json
{
  "success": true,
  "message": "FinEdge API is Live"
}
```

---

## 🧪 Testing the User Management System

### Option A: Using cURL

#### **1. Register a User**

```bash
curl -X POST http://localhost:3000/api/v1/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "SecurePass123!@"
  }'
```

Response:
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john@example.com",
      "createdAt": "2025-01-15T10:30:00.000Z",
      "updatedAt": "2025-01-15T10:30:00.000Z"
    }
  }
}
```

#### **2. Login User**

```bash
curl -X POST http://localhost:3000/api/v1/users/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "SecurePass123!@"
  }'
```

Response:
```json
{
  "success": true,
  "message": "User logged in successfully",
  "data": {
    "user": {...},
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

**Save the token for protected endpoints:**
```bash
export TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
export USER_ID="507f1f77bcf86cd799439011"
```

#### **3. Get User Profile**

```bash
curl -X GET http://localhost:3000/api/v1/users/$USER_ID \
  -H "Authorization: Bearer $TOKEN"
```

#### **4. Update User Profile**

```bash
curl -X PUT http://localhost:3000/api/v1/users/$USER_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Smith",
    "email": "john.smith@example.com"
  }'
```

#### **5. Delete User Account**

```bash
curl -X DELETE http://localhost:3000/api/v1/users/$USER_ID \
  -H "Authorization: Bearer $TOKEN"
```

---

### Option B: Using Postman

#### **Import Collection:**

1. Open Postman
2. Go to **File → Import**
3. Select `POSTMAN_USER_API.json` from the project root
4. Collection will be imported with all endpoints

#### **Configure Variables:**

1. In Postman, click **Environments** (left sidebar)
2. Create new environment called "FinEdge Development"
3. Add variables:
   - `jwt_token`: (leave empty, will be set after login)
   - `user_id`: (leave empty, will be set after registration)
   - `base_url`: `http://localhost:3000`

#### **Test Workflow:**

1. **Register** - Creates new user
2. **Login** - Gets JWT token (save to `jwt_token` variable)
3. **Get Profile** - Retrieves user data
4. **Update Profile** - Updates user info
5. **Delete Account** - Removes user

---

## 📊 MongoDB Collections

After running the API, MongoDB will have:

### **Database: finedge**
```
Collections:
├── users
│   ├── _id (ObjectId)
│   ├── name (String)
│   ├── email (String, unique)
│   ├── password (String)
│   ├── createdAt (Date)
│   └── updatedAt (Date)
│
└── transactions (for Block 2)
```

### **View Users in MongoDB:**

```bash
# Connect to MongoDB
mongosh

# Select database
use finedge

# View all users
db.users.find()

# View specific user
db.users.findOne({ email: "john@example.com" })

# Count users
db.users.countDocuments()
```

---

## 🔧 Development Environment

### **Enable Watch Mode** (Auto-restart on file changes)

```bash
npm install -g nodemon
nodemon server.js
```

Or add to `package.json`:
```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

Then run:
```bash
npm run dev
```

---

## 🐛 Troubleshooting

### **Issue: "MongoDB connection error"**

**Solution:**
- Ensure MongoDB is running: `mongod`
- Check `MONGODB_URI` in `.env`
- Verify MongoDB is accessible on default port 27017

### **Issue: "Port 3000 already in use"**

**Solution:**
```bash
# Find process using port 3000
lsof -i :3000

# Kill the process
kill -9 <PID>

# Or use different port
PORT=3001 npm start
```

### **Issue: "JWT token expired"**

**Solution:**
- Tokens expire after 24 hours
- Login again to get a new token
- Update `expiresIn` in `services/userService.js` if needed

### **Issue: "Validation error: password"**

**Solution:**
Password must:
- Be 8-30 characters long
- Contain alphanumeric characters
- Can include: @ # $ % ^ & + =

Valid examples:
- `SecurePass123!@`
- `MyPassword@2025`
- `Test#Pass$123`

### **Issue: "Email already registered"**

**Solution:**
- Email must be unique
- Use a different email or delete the user first
- MongoDB enforces unique index on email field

---

## 📈 Production Deployment

### **Before Deploying:**

1. **Update Environment Variables**
   ```env
   NODE_ENV=production
   JWT_SECRET=<use strong random string>
   MONGODB_URI=<production database URI>
   ```

2. **Update CORS Settings**
   ```javascript
   // In app.js
   app.use(cors({
     origin: ['https://yourdomain.com'],
     credentials: true
   }));
   ```

3. **Enable HTTPS**
   ```javascript
   // Use environment variable to enable HTTPS
   const https = process.env.USE_HTTPS === 'true';
   ```

4. **Set Up Error Logging**
   - Integrate with Sentry, LogRocket, or similar
   - Monitor error rates and user issues

5. **Database Backups**
   - Enable MongoDB Atlas automated backups
   - Set up regular backup schedules

6. **Rate Limiting**
   - Add rate limiting middleware to prevent abuse
   - Implement exponential backoff for failed logins

---

## 📚 API Documentation

Full API documentation available in:
- `BLOCK_1_USER_MANAGEMENT.md` - Detailed endpoint reference
- `ARCHITECTURE.md` - System architecture & data flows
- `POSTMAN_USER_API.json` - Postman collection for testing

---

## ✅ Verification Checklist

- [ ] Node.js installed (`node --version`)
- [ ] MongoDB installed and running (`mongod`)
- [ ] Dependencies installed (`npm install`)
- [ ] `.env` file created with correct values
- [ ] Server starts without errors (`npm start`)
- [ ] API responds to root endpoint (`curl http://localhost:3000/`)
- [ ] Can register user successfully
- [ ] Can login and receive JWT token
- [ ] Can access protected endpoints with token
- [ ] Can update and delete user profiles

---

## 📞 Support

For issues or questions:
1. Check this guide's Troubleshooting section
2. Review code comments in implementation files
3. Check server console for error messages
4. Review MongoDB logs for database issues

---

**Happy coding! 🚀**
