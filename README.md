# 🔐 MERN Authentication System (JWT + Email OTP)

This is a backend authentication system built using the MERN stack (MongoDB, Express, Node.js).  
It supports user registration, login, JWT authentication, protected routes, and email sending using Nodemailer.

---

## 🚀 Features

- User Registration API
- User Login API
- Password Hashing using bcrypt
- JWT Token Authentication
- Protected Routes Middleware
- User Model with MongoDB
- Email sending using Nodemailer (SMTP)
- Modular MVC structure

---

## 🛠 Tech Stack

- Node.js
- Express.js
- MongoDB + Mongoose
- JWT (jsonwebtoken)
- bcryptjs
- Nodemailer
- dotenv

---

## 📁 Project Structure

server/

config/  
→ nodemailer.js  

controllers/  
→ authController.js  
→ userController.js  

middleware/  
→ userAuth.js  

models/  
→ userModel.js  

routes/  
→ authRoutes.js  
→ userRoutes.js  

server.js

---

## ⚙️ Environment Variables (.env)

Create a .env file inside *server* folder and add:


Add these variables:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
SMTP_USER=your_email_address
SMTP_PASS=your_email_password


---

## ▶️ Run Project Locally

Step 1 — Install dependencies

cd server
npm install

Step 2 — Start server

npm run dev

Server will start on:
http://localhost:5000


---

## 🔑 API Endpoints

### Register User
POST /api/auth/register

### Login User
POST /api/auth/login

### Get User Profile (Protected Route)
GET /api/user/profile

Header required:
Authorization: Bearer <token>


---

## 🧠 Learning Outcomes

- Built REST APIs using Express
- Implemented JWT authentication
- Used MongoDB with Mongoose
- Password hashing with bcrypt
- Email sending using Nodemailer
- Middleware based route protection
- MVC backend architecture


---

## 👨‍💻 Author

Mohan Yadav  
MERN Stack Backend Developer

