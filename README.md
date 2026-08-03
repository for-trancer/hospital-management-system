# 🏥 Hospital Management System

A full-stack Hospital Management System built with the **MEAN stack** (MongoDB, Express.js, Angular, Node.js) for web-based administration and staff operations, paired with a **React Native** mobile application for patients.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Backend (Node.js + Express)](#backend-nodejs--express)
- [Frontend — Admin/Staff Portal (Angular)](#frontend--adminstaff-portal-angular)
- [Mobile App — Patients (React Native)](#mobile-app--patients-react-native)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Conventions](#api-conventions)
- [Roles & Permissions](#roles--permissions)
- [Contributing](#contributing)
- [License](#license)

---

## 🧭 Overview

This system streamlines hospital operations by connecting three key user groups:

- **Admin** — manages employees, doctors, staff, and system-wide configuration.
- **Doctors & Staff** — manage appointments, medical records, and patient data via the Angular web portal.
- **Patients** — book appointments and view medical records via the React Native mobile app.

---

## 🛠 Tech Stack

| Layer            | Technology                                      |
|-------------------|--------------------------------------------------|
| Database          | MongoDB (Mongoose ODM)                          |
| Backend            | Node.js, Express.js                             |
| Web Frontend       | Angular (Signals, RxJS)                         |
| Mobile Frontend    | React Native                                    |
| Auth               | JWT (Access + Refresh Tokens)                   |
| API Style          | RESTful                                         |

---

## 🏗 System Architecture

```
                         ┌───────────────────────┐
                         │       MongoDB          │
                         └───────────┬────────────┘
                                     │
                         ┌───────────▼────────────┐
                         │   Express.js Backend    │
                         │  (Auth, RBAC, APIs)     │
                         └──────┬────────────┬─────┘
                                │            │
                 ┌──────────────▼──┐   ┌─────▼──────────────┐
                 │  Angular Portal  │   │  React Native App   │
                 │ (Admin/Doctors/  │   │     (Patients)       │
                 │     Staff)       │   │                      │
                 └──────────────────┘   └──────────────────────┘
```

---

## ⚙ Backend (Node.js + Express)

### 🔐 Authentication & Security

- **JWT-based Authentication**
  - **Access Token** — short-lived, used to authorize API requests.
  - **Refresh Token** — long-lived, stored securely (HTTP-only cookie), used to issue new access tokens without re-login.
  - Token rotation and revocation supported.

- **Auth Middleware**
  - Verifies the access token on every protected route.
  - Attaches decoded user payload (`req.user`) to the request object.
  - Handles expired/invalid token responses uniformly.

- **Permission Middleware (RBAC enforcement)**
  - Checks the authenticated user's role/permissions against the required permission for a given endpoint.
  - Supports fine-grained, resource-level access control (e.g., only doctors can update medical records; only admin can manage employees).

### 🧯 Global Error Handling

- Centralized **Express error-handling middleware** that catches all errors (sync & async) and returns a consistent JSON error response shape:
  ```json
  {
    "success": false,
    "message": "Resource not found",
    "statusCode": 404,
    "errors": []
  }
  ```
- Distinguishes between **operational errors** (expected, e.g., validation failures) and **programming errors** (unexpected).

### 🧰 Async Handler

- A wrapper utility (`asyncHandler`) that removes the need for repetitive `try/catch` blocks in every controller.
  ```js
  const asyncHandler = (fn) => (req, res, next) =>
    Promise.resolve(fn(req, res, next)).catch(next);
  ```

### 🏭 Error Factory

- A centralized **ApiError factory/class** used to construct standardized errors across the app:
  ```js
  throw new ApiError(404, "Patient not found");
  ```
- Ensures consistent error structure (`statusCode`, `message`, `stack`, `isOperational`) passed to the global error handler.

### 📄 Pagination

- Reusable pagination utility/middleware applied across list endpoints (patients, appointments, employees, medical records).
- Supports `page`, `limit`, `sort`, and `search` query parameters.
- Returns metadata:
  ```json
  {
    "data": [],
    "pagination": {
      "totalItems": 120,
      "totalPages": 12,
      "currentPage": 1,
      "pageSize": 10
    }
  }
  ```

### 🧩 Core Backend Modules

- **Auth** — register, login, refresh token, logout.
- **Employee/Staff Management** — CRUD for doctors and staff (admin only).
- **Patient Management** — patient profiles, history.
- **Appointment Management** — booking, rescheduling, cancellation, status tracking.
- **Medical Records** — creation, retrieval, and updates by authorized doctors/staff.

---

## 🖥 Frontend — Admin/Staff Portal (Angular)

Built for **Admins, Doctors, and Staff** to manage day-to-day hospital operations.

### Key Features

- **Employee Management (Admin)** — add/edit/deactivate doctors and staff, assign roles.
- **Appointment Management** — view, approve, reschedule, and manage patient appointments.
- **Medical Records Management** — create and update patient medical records.
- **Patient Management** — view and manage patient profiles and history.
- **RBAC (Role-Based Access Control)** — UI elements and routes conditionally rendered/guarded based on user role and permissions.
- **Auth Guards** — route-level guards (`CanActivate`) to protect pages based on authentication status and role/permission.
- **Signals** — Angular Signals used for reactive, fine-grained state management (replacing/augmenting traditional RxJS state where appropriate).
- **Pagination** — reusable pagination component/directive integrated with backend paginated APIs across all list/table views.
- **HTTP Interceptors** — automatically attach access tokens to requests and handle token refresh on 401 responses.

---

## 📱 Mobile App — Patients (React Native)

Built exclusively for **Patients** to interact with the hospital remotely.

### Key Features

- **Component-Based Design** — modular, reusable UI components (cards, lists, buttons, forms) for consistency and maintainability.
- **Appointments**
  - Book new appointments.
  - View upcoming/past appointments.
  - Cancel/reschedule appointments.
- **Medical Records**
  - View personal medical history and records (read-only for patients).
- **Pagination — Infinite Scroll**
  - Appointment history and medical records lists load incrementally as the user scrolls, using cursor/page-based infinite scroll fetching from the backend paginated APIs.
- **Secure Auth**
  - JWT access/refresh token flow with secure storage (e.g., Keychain/EncryptedStorage).

---

## 📂 Project Structure

```
hospital-management-system/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   │   ├── auth.middleware.js
│   │   │   ├── permission.middleware.js
│   │   │   └── error.middleware.js
│   │   ├── models/
│   │   ├── routes/
│   │   ├── utils/
│   │   │   ├── asyncHandler.js
│   │   │   ├── ApiError.js
│   │   │   ├── ApiResponse.js
│   │   │   └── paginate.js
│   │   └── app.js
│   └── package.json
│
├── admin-portal/ (Angular)
│   ├── src/
│   │   ├── app/
│   │   │   ├── core/
│   │   │   │   ├── guards/
│   │   │   │   ├── interceptors/
│   │   │   │   └── services/
│   │   │   ├── features/
│   │   │   │   ├── appointments/
│   │   │   │   ├── medical-records/
│   │   │   │   ├── patients/
│   │   │   │   └── employees/
│   │   │   └── shared/
│   │   │       └── components/pagination/
│   └── package.json
│
└── mobile-app/ (React Native)
    ├── src/
    │   ├── components/
    │   ├── screens/
    │   │   ├── Appointments/
    │   │   └── MedicalRecords/
    │   ├── navigation/
    │   ├── services/
    │   └── hooks/
    └── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js (v18+)
- MongoDB (local or Atlas)
- Angular CLI
- React Native CLI / Expo CLI

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/hospital-management-system.git
cd hospital-management-system

# Install backend dependencies
cd backend
npm install

# Install admin portal dependencies
cd ../admin-portal
npm install

# Install mobile app dependencies
cd ../mobile-app
npm install
```

### Running the Apps

```bash
# Backend
cd backend
npm run dev

# Angular Admin Portal
cd admin-portal
ng serve

# React Native Mobile App
cd mobile-app
npx react-native run-android   # or run-ios
```

---

## 🔑 Environment Variables

Create a `.env` file in the `backend/` directory:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/hospital-db
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
ACCESS_TOKEN_EXPIRY=15m
REFRESH_TOKEN_EXPIRY=7d
CORS_ORIGIN=http://localhost:4200
```

---

## 📡 API Conventions

- Base URL: `/api/v1`
- Standard success response:
  ```json
  {
    "success": true,
    "data": {},
    "message": "Request successful"
  }
  ```
- Standard error response:
  ```json
  {
    "success": false,
    "message": "Error message",
    "statusCode": 400
  }
  ```
- Paginated endpoints accept: `?page=1&limit=10&sort=-createdAt&search=`

---

## 👥 Roles & Permissions

| Role     | Permissions                                                          |
|----------|-----------------------------------------------------------------------|
| Admin    | Manage employees/doctors/staff, full access to all modules           |
| Doctor   | Manage appointments, create/update medical records, view patients    |
| Staff    | Manage appointments, view patients, limited record access            |
| Patient  | Book/view own appointments, view own medical records (mobile only)   |

Access is enforced at two levels:
1. **Auth Middleware** — validates the JWT and identifies the user.
2. **Permission Middleware** — checks the user's role/permissions against the endpoint's required permission before granting access.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.
