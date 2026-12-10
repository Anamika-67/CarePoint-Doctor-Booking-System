# CarePoint-Doctor-Booking-System
A full-stack doctor appointment booking platform built with React, AngularJS, Node.js, Express.js and MongoDB, featuring JWT authentication, doctor search, appointment scheduling and booking management.

# 🏥 CarePoint – Doctor Appointment Booking System

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![AngularJS](https://img.shields.io/badge/AngularJS-Frontend-DD0031?logo=angularjs)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs)
![Express.js](https://img.shields.io/badge/Express.js-REST_API-black?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb)
![JWT](https://img.shields.io/badge/JWT-Authentication-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

## 📌 Project Overview

CarePoint is a full-stack healthcare appointment booking platform designed to simplify the process of finding doctors, scheduling appointments and managing consultations.

The platform provides two independent frontend implementations using React.js and AngularJS, connected to a centralized Node.js and Express.js backend with MongoDB database integration.

CarePoint aims to reduce manual appointment scheduling, improve accessibility and provide a streamlined digital healthcare booking experience.

## 🎯 Project Objectives

- Simplify doctor discovery and appointment scheduling.
- Reduce manual appointment management.
- Implement secure user authentication.
- Prevent duplicate appointment bookings.
- Provide a responsive and user-friendly interface.
- Demonstrate full-stack development and REST API integration.

## ✨ Key Features

### User Authentication
- User registration and login.
- JWT-based authentication.
- Password hashing using bcryptjs.
- Protected API routes.
- Session management and logout.

### Doctor Discovery
- Browse available doctors.
- Search doctors by name.
- Filter doctors by specialty and location.
- View experience, ratings and consultation fees.

### Appointment Management
- Select appointment dates and time slots.
- Submit patient information.
- Prevent duplicate slot bookings.
- View personal appointments.
- Cancel existing appointments.

### Dual Frontend Architecture
- Modern React.js frontend.
- AngularJS-based alternative frontend.
- Shared backend and REST APIs.
- Responsive user interface.

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | React.js, AngularJS |
| Backend | Node.js, Express.js |
| Database | MongoDB, MongoDB Atlas |
| Authentication | JWT, bcryptjs |
| Styling | HTML5, CSS3 |
| Build Tool | Vite |
| API Architecture | REST API |
| Version Control | Git, GitHub |
| Development Tools | VS Code, npm |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Patient / User] --> B[React Frontend]
    A --> C[AngularJS Frontend]
    B --> D[Express REST API]
    C --> D
    D --> E[JWT Authentication]
    D --> F[Doctor Management]
    D --> G[Appointment Management]
    E --> H[(MongoDB)]
    G --> H
    F --> I[Doctor Data]
```

## 📂 Project Structure

```text
CarePoint-Doctor-Booking-System/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── data/
│   │   └── doctors.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Doctor.js
│   │   └── Appointment.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── doctorRoutes.js
│   │   └── appointmentRoutes.js
│   ├── server.js
│   ├── .env.example
│   └── package.json
│
├── react-app/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── Auth.jsx
│   │   ├── Navbar.jsx
│   │   ├── BookingModal.jsx
│   │   ├── Appointments.jsx
│   │   ├── api.js
│   │   └── main.jsx
│   ├── index.html
│   ├── vite.config.js
│   ├── .env.example
│   └── package.json
│
├── angular-app/
│   ├── app.js
│   ├── index.html
│   └── style.css
│
├── .gitignore
├── README.md
└── LICENSE
```

## ⚙️ Installation and Setup

### Prerequisites

Ensure that the following software is installed:

- Node.js 22
- npm
- Git
- MongoDB or MongoDB Atlas
- VS Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CarePoint-Doctor-Booking-System.git

cd CarePoint-Doctor-Booking-System
```

### Step 2: Configure the Backend

```bash
cd backend
npm ci
```

Create a `.env` file inside the backend directory using `.env.example` as a template.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
JWT_EXPIRES_IN=7d
```

Start the backend server:

```bash
npm run dev
```

Backend URL:

```text
http://localhost:5000
```

### Step 3: Run the React Frontend

Open a new terminal from the project root.

```bash
cd react-app
npm ci
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

### Step 4: Run the AngularJS Frontend

Open another terminal from the project root.

```bash
cd angular-app
npx live-server --port=3001
```

AngularJS URL:

```text
http://localhost:3001
```

## 🔌 REST API Documentation

### Authentication APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register a new user |
| POST | /api/auth/login | Authenticate user |
| GET | /api/auth/me | Retrieve authenticated user |

### Doctor APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/doctors | Retrieve available doctors |
| GET | /api/doctors/:id | Retrieve doctor details |

### Appointment APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/appointments | Create appointment |
| GET | /api/appointments | Retrieve user appointments |
| GET | /api/appointments/:id | Retrieve appointment details |
| DELETE | /api/appointments/:id | Cancel appointment |

### System API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/health | Backend health check |

Protected endpoints require an authentication token:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

## 🔄 Application Workflow

1. User registers or logs into CarePoint.
2. The backend validates user credentials.
3. A JWT authentication token is generated.
4. The user searches for available doctors.
5. The user selects a doctor, date and time slot.
6. The backend validates appointment availability.
7. Appointment details are stored in MongoDB.
8. The user can view or cancel their appointments.

## 🔐 Security Features

- JWT-based authentication.
- Password hashing using bcryptjs.
- Protected appointment routes.
- User-specific appointment access.
- Server-side appointment validation.
- Duplicate appointment prevention.
- Environment-based credential management.
- Cross-Origin Resource Sharing configuration.

Never upload your `.env` file, database credentials or JWT secret to GitHub.

## 📈 Future Enhancements

- AI-powered doctor recommendations.
- Intelligent symptom-based doctor discovery.
- Online video consultation.
- Doctor and administrator dashboards.
- Email and SMS appointment reminders.
- Online payment integration.
- Electronic medical records.
- Multilingual support.
- Advanced healthcare analytics.
- Cloud deployment and scalability.

## 🧪 Project Status

- Source code available.
- React and AngularJS frontend implementations.
- Backend REST API implemented.
- MongoDB integration implemented.
- JavaScript syntax validation completed.
- End-to-end runtime testing pending.
- Production deployment pending.

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a pull request.

## ⚠️ Disclaimer

CarePoint is an educational and portfolio project.

It is not intended for production medical services, clinical decision-making or emergency healthcare. Use fictional patient information for testing and demonstrations.

AngularJS is included for academic demonstration and is no longer officially supported.

## 📄 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## 👩‍💻 Developer

**Anamika Bhattacharjee**

BCA | Brainware University

Full-Stack Development | Artificial Intelligence |
Machine Learning | Technology Innovation

---

### ⭐ Support the Project

If you find this project useful, consider giving the repository a star.

**CarePoint — Simplifying Healthcare Through Technology.**
