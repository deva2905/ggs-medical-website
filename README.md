# 🩺 Heart Care Centre — Clinic Management System

A full-stack clinic management platform designed for a cardiology practice. The application provides patients with an intuitive appointment booking experience and gives clinic administrators a secure dashboard to manage appointments and patient records.

## ✨ Key Features

### Patient Portal
- Responsive, mobile-friendly interface.
- Appointment booking with form validation.
- Clinic information, doctor credentials and services.
- Integrated clinic location map.
- Seamless navigation using React Router.

### Admin Dashboard
- Secure administrator authentication.
- Password hashing using bcrypt.
- JWT-based authentication and protected API routes.
- Patient and appointment management.
- Appointment status updates: Pending, Confirmed and Cancelled.
- MySQL queries for retrieving patient and appointment information.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Routing | React Router DOM |
| Backend | Node.js, Express.js |
| Authentication | JWT, bcrypt |
| Database | MySQL |
| Icons | Lucide React |

## 📁 Project Structure

```text
ggs-medical-website/
├── frontend/
│   ├── src/
│   └── package.json
├── backend/
│   ├── routes/
│   ├── package.json
│   └── server.js
└── README.md
```

*Note: Adjust this structure to match the actual repository folders.*

## ⚙️ Getting Started

### Prerequisites
- Node.js and npm
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone https://github.com/deva2905/ggs-medical-website.git
cd ggs-medical-website
```

### 2. Configure the database

Create a MySQL database named `ggs_medical` and configure the required tables.

Use your database credentials in the backend environment configuration.

### 3. Configure environment variables

Create a `.env` file in the backend directory.

Add the required configuration:

```env
DB_HOST=localhost
DB_USER=your_username
DB_PASSWORD=your_password
DB_NAME=ggs_medical
JWT_SECRET=your_secret_key
PORT=5000
```

Use the actual variable names expected by your backend code.

### 4. Install dependencies

Install frontend dependencies:

```bash
cd frontend
npm install
```

Install backend dependencies:

```bash
cd ../backend
npm install
```

### 5. Run the application

Start the backend:

```bash
npm start
```

In a separate terminal, start the frontend:

```bash
cd frontend
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 🔐 Security

- Password hashing with bcrypt.
- JWT-based authentication.
- Protected administrative routes.
- Environment-based configuration for sensitive credentials.

## 👨‍💻 Developer

**Deva Nandan**

[GitHub Profile](https://github.com/deva2905)

---

*Built as a full-stack web development project to demonstrate frontend development, backend API design, database integration and authentication.*
