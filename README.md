# 🏠 Hyperlocal Job Matching Platform for Skilled Workers

A production-ready, full-stack MERN (MongoDB, Express.js, React, Node.js) application designed to bridge the gap between local skilled service professionals (plumbers, electricians, carpenters, etc.) and customers. The platform covers the entire lifecycle of hyperlocal service procurement—from discovery and smart location-based matching to real-time communication, booking management, secure payments, and administrative oversight.

---

## 📋 Table of Contents
- [System Architecture](#-system-architecture)
- [Key Features](#-key-features)
- [Technology Stack](#%EF%B8%8F-technology-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Quick Start (Windows)](#quick-start-windows)
  - [Manual Installation](#manual-installation)
- [Environment Configuration](#-environment-configuration)
  - [Backend Configuration (`backend/.env`)](#backend-configuration-backendenv)
  - [Frontend Configuration (`frontend/.env`)](#frontend-configuration-frontendenv)
- [User Roles & Workflows](#-user-roles--workflows)
- [Integrations Setup](#-integrations-setup)
  - [Google Maps API](#1-google-maps-api)
  - [Twilio SMS Service](#2-twilio-sms-service)
  - [Razorpay Payment Gateway](#3-razorpay-payment-gateway)
- [Testing & Verification](#-testing--verification)
- [License](#-license)

---

## ⚙️ System Architecture

The platform is built on a decoupled client-server architecture, utilizing a RESTful API backend and a responsive Single Page Application (SPA) frontend.

```mermaid
graph TD
    subgraph Client Layer
        A[React SPA] -->|HTTP / JSON| B[Axios Client]
        A -->|Maps UI| C[Google Maps JS SDK]
    end

    subgraph Server Layer
        B -->|API Requests| D[Express.js Server]
        D -->|Auth Middleware| E[JWT Validation]
        D -->|Uploads| F[Multer / Cloudinary]
        D -->|Controllers| G[Business Logic]
    end

    subgraph Data & Services Layer
        G -->|Mongoose ODM| H[(MongoDB Database)]
        G -->|SMS Alerts| I[Twilio API]
        G -->|Payments| J[Razorpay API]
    end
```

---

## ✨ Key Features

### 🔐 Secure Authentication & Session Management
- **Role-Based Access Control (RBAC)**: Distinct profiles and permissions for Customers, Workers, and Administrators.
- **JWT Authentication**: Secure token-based sessions with HTTP headers and client-side storage persistence.
- **Password Hashing**: Cryptographic password protection using `bcryptjs`.

### 👷 Worker Profile & Verification Lifecycle
- **Detailed Profiles**: Workers showcase skills, hourly rates, experience, and service radius.
- **Media Uploads**: Direct profile picture upload integrated with Cloudinary (supports standard image formats including iPhone HEIC/HEIF format).
- **Administrative Verification**: To prevent fraud, newly registered workers are hidden from search results until manually verified by an administrator.

### 🎯 Smart Search & Hyperlocal Recommendation
- **Service Categories**: Filter workers by specialized services (e.g., plumbing, electrical, cleaning).
- **Location-Based Search**: Direct integration with Google Maps API to search for workers by geographic proximity.
- **Advanced Filtering**: Sort and filter search results by distance, hourly rate, rating, and years of experience.
- **Availability Toggle**: Real-time online/offline status updates for workers.

### 📅 Booking & Scheduling System
- **Job Booking**: Customers can schedule services for specific dates and times with instant estimates.
- **State Machine Workflow**: Bookings transition through a structured lifecycle: `Pending` ➔ `Accepted` ➔ `On the Way` ➔ `Completed` (or `Cancelled`).
- **Emergency Bookings**: High-priority scheduling options for urgent service requests.

### 💬 Real-Time Messaging & Notifications
- **In-App Chat**: Secure direct messaging channel between customers and assigned workers.
- **Unread Counters**: Real-time visual alerts for unread message counts.
- **SMS Notifications**: Automated SMS updates dispatched via Twilio to notify users of booking changes and arrivals.

### 🏆 Centralized Administrative Dashboard
- **Key Metrics**: Real-time tracking of total platform revenue, active bookings, and registered users.
- **Worker Verification CRUD**: Full administrative controls to view, edit, verify, or delete worker profiles.
- **Platform Analytics**: Visual analytics showing service demand distribution and top-earning service providers.

---

## 🛠️ Technology Stack

### Backend (API Server)
- **Runtime Environment**: Node.js (v14.x or higher)
- **Web Framework**: Express.js
- **Database**: MongoDB (NoSQL)
- **Object Data Modeling**: Mongoose
- **Authentication**: JSON Web Tokens (JWT) & Bcrypt
- **File Handling**: Multer & Cloudinary SDK
- **Integrations**: Twilio SDK (SMS), Razorpay SDK (Payments)

### Frontend (Client SPA)
- **UI Library**: React.js (v18.x)
- **Routing**: React Router DOM (v6)
- **HTTP Client**: Axios
- **Mapping Services**: Google Maps JavaScript API
- **Data Visualization**: Recharts (for admin analytics)
- **Notifications**: React Toastify (non-blocking toast alerts)

---

## 📁 Project Structure

This repository contains only the clean, production-ready codebase, free from environment files, dependencies, and local development cache files.

```
├── backend/
│   ├── config/          # Database connection settings
│   ├── controllers/     # Controller modules (business logic)
│   ├── middleware/      # Authentication & route protection middleware
│   ├── models/          # MongoDB schemas and Mongoose models
│   ├── routes/          # Express API route declarations
│   ├── utils/           # Utility helpers (SMS, payments, file upload)
│   ├── .env.example     # Template for backend environment configurations
│   ├── createAdmin.js   # CLI utility to seed the initial platform administrator
│   └── server.js        # Express application entry point
│
├── frontend/
│   ├── public/          # Static assets (HTML entry, icons)
│   └── src/
│       ├── components/  # Reusable UI components (Navbar, Footer, ProtectedRoutes)
│       ├── context/     # React Context providers for global auth state
│       ├── pages/       # View components (Dashboard, Search, Bookings, Admin)
│       ├── utils/       # Client-side utility helpers
│       ├── App.js       # Main routing configuration
│       └── index.js     # React application entry point
│
├── .gitignore           # Global git ignore configuration
├── setup.bat            # Automated Windows installation script
├── setup.sh             # Automated Unix/macOS installation script
├── start.bat            # Automated Windows startup script
└── README.md            # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
Before setting up the project, ensure you have the following installed:
- **Node.js** (v14.0.0 or higher)
- **npm** (v6.0.0 or higher)
- **MongoDB Community Server** (running locally on `mongodb://localhost:27017` or an active MongoDB Atlas cluster URI)

---

### Quick Start (Windows)

The repository provides automated batch scripts to quickly initialize and run the application.

1. **Install Dependencies**:
   Double-click `setup.bat` or run it in your terminal:
   ```cmd
   setup.bat
   ```
   *This script automatically installs all required dependencies for both the frontend and backend.*

2. **Start the Platform**:
   Double-click `start.bat` or run it in your terminal:
   ```cmd
   start.bat
   ```
   *This script launches both the Express API server (port 5000) and the React development server (port 3001) concurrently.*

---

### Manual Installation

If you prefer manual configuration or are on macOS/Linux:

1. **Configure Environment Files**:
   - Navigate to the `backend` directory, duplicate `.env.example` as `.env`, and fill in your credentials.
   - Navigate to the `frontend` directory, create a `.env` file, and add your API URL and Google Maps key.
   *(Refer to the [Environment Configuration](#-environment-configuration) section below for details).*

2. **Install Backend Dependencies & Start Server**:
   ```bash
   cd backend
   npm install
   npm start
   ```

3. **Install Frontend Dependencies & Start Client**:
   Open a new terminal window:
   ```bash
   cd frontend
   npm install
   npm start
   ```

4. **Access the Applications**:
   - **Frontend Interface**: [http://localhost:3001](http://localhost:3001)
   - **Backend API Server**: [http://localhost:5000](http://localhost:5000)

---

## 🔧 Environment Configuration

The application requires specific environment configurations to enable external services.

### Backend Configuration (`backend/.env`)
Create a `.env` file in the `backend/` directory with the following variables:

```env
# Server settings
PORT=5000
MONGODB_URI=mongodb://localhost:27017/hyperlocal-jobs

# Security
JWT_SECRET=your_secure_jwt_secret_string_here
JWT_EXPIRE=7d

# Cloudinary (Profile Image Uploads)
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Razorpay (Payments Integration)
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

# Google Maps API (Backend Geocoding validation)
GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# Twilio (SMS Notifications - Optional)
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number
```

### Frontend Configuration (`frontend/.env`)
Create a `.env` file in the `frontend/` directory with the following variables:

```env
# Backend API connection URL
REACT_APP_API_URL=http://localhost:5000

# Google Maps API (Frontend Interactive Map & Place Autocomplete)
REACT_APP_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

*Note: The platform is built to operate in **Demo Mode** if optional integrations like Twilio, Razorpay, or Google Maps are not configured. SMS alerts will write to the server console, payments will bypass live verification, and maps will fall back to standard coordinates.*

---

## 👥 User Roles & Workflows

### 1. The Customer Journey
1. **Register & Login**: Register a new account selecting the **Customer** role.
2. **Search**: Browse verified local workers. Use filters for specific services, proximity, pricing, and ratings.
3. **Book**: Select a worker, choose a date and time slot, select a payment option (Cash, UPI, or Online), and submit the booking.
4. **Interact**: Open the chat window to communicate project specifics directly with the worker.
5. **Review**: Once the worker marks the job as `Completed`, rate the service and submit a review.

### 2. The Worker Journey
1. **Register**: Sign up and select the **Worker** role. Complete the profile by selecting services, hourly rate, and experience.
2. **Pending State**: The profile will not appear in search results until approved by the administrator.
3. **Job Management**: Once verified, receive live booking requests. Change status from `Pending` ➔ `Accepted` ➔ `On the Way` ➔ `Completed`.
4. **Earnings & Stats**: Track completed jobs, customer ratings, and total earnings directly on the worker dashboard.

### 3. The Administrator Journey
1. **Admin Creation**: Since there is no public admin registration, initialize the administrator account via the CLI tool:
   ```bash
   cd backend
   node createAdmin.js
   ```
   *Follow the command line prompts to enter an admin email and secure password.*
2. **Login**: Authenticate at the login portal.
3. **Verify Workers**: Review pending worker registrations and approve or reject profiles.
4. **Manage Profiles**: Full CRUD authority to update worker details or delete records from the system.
5. **Monitor Analytics**: Inspect platform-wide financial metrics, active bookings, and service categories with high user demand.

---

## 🔌 Integrations Setup

### 1. Google Maps API
- Visit the [Google Cloud Console](https://console.cloud.google.com/).
- Create a new project and enable the **Maps JavaScript API**, **Places API**, and **Geocoding API**.
- Generate an API Key and restrict it to your application's domain for production.
- Add the key to both your frontend and backend environment configurations.

### 2. Twilio SMS Service
- Register an account at [Twilio](https://www.twilio.com/).
- Purchase or claim a virtual Twilio phone number.
- Retrieve your **Account SID** and **Auth Token** from the Twilio Console dashboard.
- Update the backend `.env` variables to enable automated SMS notifications.

### 3. Razorpay Payment Gateway
- Set up a merchant account at [Razorpay](https://razorpay.com/).
- Navigate to the API Keys section in your dashboard and generate key pairs in **Test Mode**.
- Add the **Key ID** and **Key Secret** to your backend `.env` file to handle secure transactional requests.

---

## 🧪 Testing & Verification

To verify the platform end-to-end:
1. Initialize the admin user: `node createAdmin.js` in the `backend/` folder.
2. Register a new worker profile via the frontend client.
3. Log in as the administrator, navigate to the Admin Dashboard, and verify the newly registered worker.
4. Log out and register a new customer profile.
5. Search for the verified worker, book their services, and verify the checkout flow.
6. Check the worker dashboard to accept the booking, and exchange a few messages in the in-app chat to confirm real-time synchronization.

## 📄 Proprietary License & Usage Terms

⚠️ **PROPRIETARY AND LICENSED WORK — UNAUTHORIZED USE IS STRICTLY PROHIBITED**

This software and its entire codebase are strictly proprietary and protected under international copyright and intellectual property protections. All rights are reserved by the repository owner.

* **No Copying or Distribution**: You are strictly prohibited from copying, distributing, modifying, publishing, or using this codebase (in whole or in part) for any commercial, non-commercial, or educational application without explicit written consent.
* **Unauthorized Use Policy**: DO NOT USE THIS PROJECT. Any unauthorized deployment, reproduction, distribution, or commercialization of this project will result in immediate prosecution, court action, and civil liability.
* **Inquiries**: For permissions or inquiries, please contact the repository owner directly.

