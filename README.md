# 🏥 DoctorCare – Doctor Appointment Management System

DoctorCare is a full-stack web application designed to simplify and streamline the doctor appointment booking process. It provides a centralized platform where patients can find doctors, check their availability, and book appointments online.

The application supports three different actors – **Admin, Doctor, and Patient** – with role-based access and functionalities.

## 🚀 Project Overview

DoctorCare aims to make healthcare appointment management easier by connecting patients, doctors, and administrators through a single platform.

The system provides:
- Efficient doctor and specialty management.
- Online appointment booking and cancellation.
- Doctor availability and schedule management.
- Appointment tracking and status updates.
- Separate dashboards for different user roles.

## 🛠️ Technologies Used

### Frontend
- Angular
- TypeScript
- HTML5
- CSS3
- Bootstrap / Custom CSS
- Angular Router
- Angular HTTP Client

### Backend
- C#
- ASP.NET Core Web API
- .NET 10
- Entity Framework Core
- RESTful APIs
- JWT Authentication
- Role-Based Authorization

### Database
- Microsoft SQL Server
- SQL Server Management Studio (SSMS)

### Development Tools
- Visual Studio
- Visual Studio Code
- SQL Server Management Studio
- Git
- GitHub
- Swagger / OpenAPI

## 👥 User Roles and Features

### 1. Admin Portal

The Admin manages the overall healthcare appointment system.

**Features:**
- Admin Dashboard
- View dashboard statistics and summaries
- Manage Doctors (Add, View, Edit, Delete)
- Manage Specialties (Add, View, Edit, Delete)
- Manage Doctor Availability
- View and Manage Appointments
- View Patient Details
- Monitor appointment activities

### 2. Doctor Portal

The Doctor manages appointments and patient-related information.

**Features:**
- Doctor Dashboard
- View My Appointments
- View Scheduled Appointments
- View Patient Details
- Manage Availability
- Update Appointment Status
- Track Appointment History

### 3. Patient Portal

Patients can search for doctors and manage their appointments.

**Features:**
- Patient Registration and Login
- Patient Dashboard
- Find Doctors
- Browse Medical Specialties
- View Doctor Details
- Check Doctor Availability
- Book Appointments
- Select Consultation Mode
- View My Appointments
- Cancel Appointments
- Manage Patient Profile

## 🏗️ Project Architecture

The application follows a three-tier architecture:

1. **Presentation Layer:** Angular frontend for user interaction.
2. **Business Logic Layer:** ASP.NET Core Web API for application logic and processing.
3. **Data Access Layer:** Entity Framework Core for database operations with SQL Server.

### Application Flow

```text
          Angular Frontend
                 |
                 |
          ASP.NET Core API
                 |
                 |
       Entity Framework Core
                 |
                 |
          SQL Server Database
```

## 📂 Project Structure

```text
DoctorCare/
│
├── Doctorcare/
│   └── DoctorCare Backend
│       ├── DoctorCare.Api
│       ├── DoctorCare.Core
│       ├── DoctorCare.Data
│       └── Other Backend Files
│
├── doctorcare-frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── core/
│   │   │   ├── layouts/
│   │   │   ├── pages/
│   │   │   ├── services/
│   │   │   ├── models/
│   │   │   └── app.routes.ts
│   │   ├── assets/
│   │   └── styles.css
│   ├── angular.json
│   ├── package.json
│   └── tsconfig.json
│
├── .gitignore
└── README.md
```

*The folder names above describe the main project organization. Adjust individual subfolder names if your local project structure differs.*

## ⚙️ Installation and Setup

### Prerequisites

Install the following software before running the application:

- .NET 10 SDK
- Node.js and npm
- Angular CLI
- Microsoft SQL Server
- SQL Server Management Studio
- Visual Studio / Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/Devadharshini-2005/DoctorCare.git
```

Navigate into the project:

```bash
cd DoctorCare
```

### 2. Backend Setup

1. Open the backend solution in Visual Studio.
2. Configure the SQL Server connection string in `appsettings.json`.
3. Update the database connection details according to your SQL Server instance.
4. Apply Entity Framework Core migrations if required.

```bash
dotnet restore
dotnet build
dotnet ef database update
```

5. Run the ASP.NET Core Web API.

```bash
dotnet run
```

**Backend API URL:**

```text
https://localhost:7007
```

**Swagger API Documentation:**

```text
https://localhost:7007/swagger
```

### 3. Frontend Setup

Open a new terminal and navigate to the Angular frontend:

```bash
cd doctorcare-frontend
```

Install the dependencies:

```bash
npm install
```

Run the Angular application:

```bash
ng serve
```

Open the application in your browser:

```text
http://localhost:4200
```

Make sure the backend API is running before using the frontend application.

## 🗄️ Database

DoctorCare uses Microsoft SQL Server as its relational database.

The database contains the following main entities:

- Patients
- Doctors
- Specialties
- Availabilities
- Appointments

Entity Framework Core is used for database operations, relationships, and migrations.

## 🔐 Authentication and Authorization

- JWT-based authentication.
- Secure user login and registration.
- Role-based access control.
- Separate access for Admin, Doctor, and Patient.
- Protected application routes.

## 📅 Appointment Management

The appointment management module supports:

- Doctor availability checking.
- Appointment scheduling.
- Online and in-person consultation modes.
- Appointment cancellation.
- Appointment status management.
- Appointment tracking.

## 🎯 Future Enhancements

- Email and SMS appointment notifications.
- Online payment integration.
- Prescription management.
- Medical report uploads.
- Appointment reminders.

## 👩‍💻 Developed By

**Devadharshini S.**

B.E. Computer Science and Engineering

PSNA College of Engineering and Technology

GitHub: [Devadharshini-2005](https://github.com/Devadharshini-2005)

---

⭐ If you find this project useful, consider giving the repository a star!

