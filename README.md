
# Hackerthorn university Portal System

## Complete University Management System

OPUS is a comprehensive student portal system designed for managing university operations including student registration, course management, assessments, results, accommodation, and administrative functions.

---

## 📋 Table of Contents

1. [Features](#features)
2. [System Architecture](#system-architecture)
3. [Installation](#installation)
4. [Database Setup](#database-setup)
5. [Backend Setup](#backend-setup)
6. [Frontend Setup](#frontend-setup)
7. [User Roles](#user-roles)
8. [API Documentation](#api-documentation)
9. [File Structure](#file-structure)

---

## ✨ Features

### Student Portal
- ✅ New application submission
- ✅ Application status tracking
- ✅ Course registration
- ✅ View enrolled courses
- ✅ Check results and CA scores
- ✅ Download course documents
- ✅ Submit change of program/mode/campus applications
- ✅ Accommodation application
- ✅ Fee payment tracking
- ✅ Withdrawal application

### Lecturer Portal
- ✅ View assigned courses
- ✅ Access student lists
- ✅ Create assessments
- ✅ Upload student scores
- ✅ Upload final results
- ✅ Upload course documents
- ✅ View student performance

### Dean Portal
- ✅ Dashboard with statistics
- ✅ Approve/decline all applications
- ✅ Manage accommodation requests
- ✅ View department performance
- ✅ Access to all system functions

### Registrar Portal
- ✅ Review and process applications
- ✅ Approve/decline new student applications
- ✅ Create student accounts
- ✅ Manage student records
- ✅ Generate student numbers
- ✅ Toggle student account status

### Application Types Supported
1. **New Application** - For prospective students
2. **Change of Program** - Request program transfer
3. **Change of Study Mode** - Switch between full-time/part-time/distance
4. **Change of Campus** - Transfer to different campus
5. **Withdrawal** - Request to withdraw from studies

### Courses Included
The system comes pre-configured with Computer Engineering courses:
- CS101: Object-Oriented Programming in C++
- CS102: Object-Oriented Programming in Java
- CS201: Data Structures and Algorithms
- CS202: Database Management Systems
- CS203: Computer Architecture and Organization
- CS204: Operating Systems
- CS230: Software Engineering (Main Program)
- CS301: Web Development (HTML/CSS/JavaScript)
- CS302: Python Programming
- CS401: Project Management
- MTH101 & MTH102: Engineering Mathematics I & II
- ENG101: Communication Skills

---

🏗️ System Architecture

  Technology Stack

**Backend:**
- Node.js with Express.js
- MySQL Database
- Session-based authentication
- RESTful API architecture

**Frontend:**
- React.js
- Modern CSS with animations
- Responsive design
- Component-based architecture

**Security:**
- Helmet.js for security headers
- bcryptjs for password hashing
- Session management with MySQL store
- SQL injection prevention
- Input validation and sanitization
- Audit logging for all actions

---

## 🚀 Installation

### Prerequisites
- Node.js (v16 or higher)
- MySQL (v8.0 or higher)
- npm or yarn package manager

### Quick Start

1. **Clone the repository**
```bash
git clone <repository-url>
cd opus-portal
```

---

## 💾 Database Setup

### 1. Create Database

```bash
mysql -u root -p
```

```sql
CREATE DATABASE opus_portal;
USE opus_portal;
```

### 2. Run Schema

```bash
mysql -u root -p opus_portal < database/schema.sql
```

The schema includes:
- 20+ tables for complete system functionality
- Indexes for optimal performance
- Foreign key constraints for data integrity
- Sample data for courses and campuses

### 3. Key Tables

- **users** - Authentication and user management
- **students** - Student records
- **lecturers** - Lecturer information
- **courses** - Course catalog
- **applications** - All application types
- **student_course_registrations** - Course enrollments
- **course_results** - Final grades
- **assessments** - CA assignments
- **student_scores** - Individual CA scores
- **accommodations** - Housing applications
- **payments** - Fee payment tracking
- **audit_logs** - System activity tracking

---

## ⚙️ Backend Setup

### 1. Navigate to Backend

```bash
cd backend
```

### 2. Install Dependencies

```bash
npm install
```

This installs:
- express - Web framework
- mysql2 - Database driver
- bcryptjs - Password hashing
- cors - Cross-origin resource sharing
- helmet - Security middleware
- express-session - Session management
- multer - File upload handling
- morgan - HTTP request logger

### 3. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with your settings:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=opus_portal
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
SESSION_SECRET=your_secret_key_here
```

### 4. Create Upload Directories

```bash
mkdir -p uploads/documents
mkdir -p uploads/temp
```

### 5. Start Server

**Development:**
```bash
npm run dev
```

**Production:**
```bash
npm start
```

Server will run on `http://localhost:5000`

---

## 🎨 Frontend Setup

### 1. Navigate to Frontend

```bash
cd frontend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create package.json (if not exists)

```json
{
  "name": "opus-portal-frontend",
  "version": "1.0.0",
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.0"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build"
  }
}
```

### 4. Start Development Server

```bash
npm start
```

Frontend will run on `http://localhost:3000`

---

## 👥 User Roles

### 1. Student
**Default Login:**
- Email: (from approved application)
- Password: (application number)

**Capabilities:**
- View dashboard
- Register for courses
- View results and CA scores
- Apply for accommodation
- Submit applications
- Download documents

### 2. Lecturer
**Capabilities:**
- View assigned courses
- Manage student lists
- Create assessments
- Upload scores
- Submit final results
- Upload course materials

### 3. Dean
**Capabilities:**
- All student and lecturer functions
- Approve/decline applications
- Manage accommodation
- View system statistics
- Access all departments

### 4. Registrar
**Capabilities:**
- Process new applications
- Create student accounts
- Approve/decline all applications
- Manage student records
- System administration

---

## 📚 API Documentation

### Authentication Endpoints

#### POST `/api/auth/login`
Login user
```json
{
  "email": "student@example.com",
  "password": "password123",
  "userType": "student"
}
```

#### POST `/api/auth/logout`
Logout current user

#### POST `/api/auth/change-password`
Change user password

#### GET `/api/auth/session`
Get current session info

### Application Endpoints

#### POST `/api/applications/new`
Submit new student application

#### POST `/api/applications/change-program`
Submit change of program application

#### POST `/api/applications/change-mode`
Submit change of study mode

#### POST `/api/applications/change-campus`
Submit change of campus

#### POST `/api/applications/withdrawal`
Submit withdrawal application

#### GET `/api/applications/status/:applicationNumber`
Check application status

### Student Endpoints

#### GET `/api/student/dashboard`
Get student dashboard data

#### GET `/api/student/courses`
Get enrolled courses

#### GET `/api/student/results`
Get academic results

#### POST `/api/student/register-courses`
Register for courses

### Lecturer Endpoints

#### GET `/api/lecturer/dashboard`
Get lecturer dashboard

#### GET `/api/lecturer/courses/:courseId/students`
Get students in course

#### POST `/api/lecturer/assessments/create`
Create new assessment

#### POST `/api/lecturer/assessments/:id/scores`
Upload student scores

#### POST `/api/lecturer/results/upload`
Upload final course results

#### POST `/api/lecturer/documents/upload`
Upload course documents

### Registrar Endpoints

#### GET `/api/registrar/applications`
Get all applications

#### POST `/api/registrar/applications/:id/approve`
Approve application

#### POST `/api/registrar/applications/:id/decline`
Decline application

#### GET `/api/registrar/students`
Get all students

### Accommodation Endpoints

#### GET `/api/accommodation/rooms`
Get available rooms

#### POST `/api/accommodation/apply`
Submit accommodation application

#### GET `/api/accommodation/my-applications`
Get student's applications

#### POST `/api/accommodation/applications/:id/approve`
Approve accommodation (Dean/Admin)

---

## 📁 File Structure

```
opus-portal/
├── backend/
│   ├── config/
│   │   └── database.js          # Database configuration
│   ├── middleware/
│   │   ├── auth.js               # Authentication middleware
│   │   ├── errorHandler.js      # Error handling
│   │   └── notFound.js           # 404 handler
│   ├── routes/
│   │   ├── auth.js               # Authentication routes
│   │   ├── student.js            # Student routes
│   │   ├── lecturer.js           # Lecturer routes
│   │   ├── dean.js               # Dean routes
│   │   ├── registrar.js          # Registrar routes
│   │   ├── applications.js       # Application routes
│   │   ├── courses.js            # Course routes
│   │   ├── assessments.js        # Assessment routes
│   │   ├── accommodation.js      # Accommodation routes
│   │   ├── documents.js          # Document routes
│   │   └── payments.js           # Payment routes
│   ├── utils/
│   │   ├── helpers.js            # Helper functions
│   │   └── auditLog.js           # Audit logging
│   ├── uploads/                  # File uploads directory
│   ├── server.js                 # Main server file
│   ├── package.json              # Backend dependencies
│   └── .env.example              # Environment template
├── database/
│   └── schema.sql                # Complete database schema
├── frontend/
│   ├── src/
│   │   ├── App.jsx               # Main React component
│   │   ├── App.css               # Styling
│   │   └── index.jsx             # Entry point
│   └── package.json              # Frontend dependencies
└── docs/
    └── README.md                 # This file
```

---

## 🔐 Security Features

1. **Password Security**
   - bcrypt hashing with salt
   - Minimum password requirements
   - Secure password reset

2. **Session Management**
   - Secure session cookies
   - Session timeout
   - MySQL session store

3. **Input Validation**
   - SQL injection prevention
   - XSS protection
   - CSRF protection

4. **Audit Logging**
   - All user actions logged
   - IP address tracking
   - User agent tracking

5. **Access Control**
   - Role-based permissions
   - Route-level authentication
   - Action-level authorization

---

## 🎯 Default Credentials

### For Testing (After Database Setup)

You'll need to:
1. Submit a new application through the portal
2. Have the registrar approve it
3. Login with generated credentials

Or manually insert test users:

```sql
-- Insert test registrar
INSERT INTO users (email, password_hash, user_type, is_active) 
VALUES ('registrar@opus.edu', '$2a$10$YourHashedPasswordHere', 'registrar', TRUE);
```

---

## 🛠️ Development

### Running in Development Mode

**Backend:**
```bash
cd backend
npm run dev
```

**Frontend:**
```bash
cd frontend
npm start
```

### Building for Production

**Frontend:**
```bash
cd frontend
npm run build
```

**Backend:**
```bash
cd backend
NODE_ENV=production npm start
```

---

## 📊 Database Management

### Backup Database

```bash
mysqldump -u root -p opus_portal > backup.sql
```

### Restore Database

```bash
mysql -u root -p opus_portal < backup.sql
```

### Reset Database

```bash
mysql -u root -p opus_portal < database/schema.sql
```

---

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Check MySQL is running
   - Verify credentials in `.env`
   - Ensure database exists

2. **Port Already in Use**
   - Change PORT in `.env`
   - Kill process using port

3. **CORS Issues**
   - Check FRONTEND_URL in `.env`
   - Verify CORS configuration

4. **File Upload Errors**
   - Check upload directory exists
   - Verify file permissions
   - Check file size limits

---

## 📝 License

MIT License - Feel free to use for educational purposes

---

## 👨‍💻 Support

For issues or questions:
1. Check documentation
2. Review error logs
3. Contact system administrator

---

## 🚀 Future Enhancements

- Email notifications
- SMS integration
- Online exam module
- Mobile application
- Payment gateway integration
- Transcript generation
- Grade appeal system
- Parent portal

---

**Built with ❤️ by Florence and Bornface for Education**
