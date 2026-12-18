#  Eventora – Event Booking System

**Eventora** is a full-stack event booking web application built using the MERN stack. It allows users to explore events, book seats, and manage their bookings, while administrators can manage events and monitor booking requests through a dedicated dashboard.

##  Features

###  User Features
- User registration and login.
- Secure authentication using JWT.
- OTP-based email verification.
- Browse and explore available events.
- Book event tickets with seat availability validation.
- View and manage bookings.
- Responsive and user-friendly interface.

###  Admin Features
- Dedicated admin dashboard.
- Add, update, and delete events.
- Manage event bookings.
- View user booking requests.
- Accept and manage booking requests.
- Monitor booking information.

###  Security Features
- JWT-based authentication and authorization.
- Password hashing using bcryptjs.
- Email OTP verification using Nodemailer.
- OTP expiration after 5 minutes.
- Backend validation for booking and seat availability.
- Protected admin routes.

##  Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Tailwind CSS | Styling and responsive UI |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modeling |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Nodemailer | Email and OTP verification |
| Axios | API communication |
| React Router | Client-side navigation |

##  Project Structure

```text
Eventora/
│
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── context/
│       ├── assets/
│       └── App.jsx
│
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Eventora
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the server directory.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
EMAIL_USER=your_email
EMAIL_PASS=your_email_app_password
```

Never upload your actual `.env` file or credentials to GitHub.

### 5. Run the Application

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

Open the local URL displayed by Vite in your browser.

##  Application Workflow

1. Users register and verify their email through OTP.
2. Users log in securely using their credentials.
3. Users explore available events.
4. Users select an event and request a booking.
5. The backend validates seat availability.
6. Administrators manage events and booking requests through the admin dashboard.

##  Authentication and OTP Verification

Eventora uses JWT-based authentication to secure user sessions. Passwords are hashed using bcryptjs before storage.

During email verification, a one-time password (OTP) is sent using Nodemailer. The OTP remains valid for 5 minutes.

##  Project Objective

The main objective of Eventora is to simplify event discovery and booking through a centralized platform. It provides users with an easy booking experience and gives administrators tools to manage events and booking requests efficiently.

##  Developer

**Aadesh Sharma**

- GitHub: https://github.com/aadesh73132/Eventora-Event-Booking-System
- Project: Eventora – Event Booking System

---

⭐ If you find this project useful, consider giving it a star!
