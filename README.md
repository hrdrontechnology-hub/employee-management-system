# Employee Management System

A full-stack app to manage employees, track their departments, roles, and attendance.

## Features
- View all employees with department and role
- Add new employees
- Track attendance by date and status
- All data saved to PostgreSQL

## Tech Stack
- **Frontend:** React + Vite
- **Backend:** Node.js + Express
- **Database:** PostgreSQL

## Getting Started

### Prerequisites
- Node.js
- PostgreSQL

### Setup

1. **Create the database**
```bash
psql -U postgres -c "CREATE DATABASE portfolio;"
psql -U postgres -d portfolio -f database.sql
```

2. **Configure the backend**
```bash
cd backend
cp .env.example .env
# Edit .env and set your PostgreSQL password
```

3. **Install dependencies**
```bash
cd backend && npm install
cd ../frontend && npm install
```

4. **Start the app**

In one terminal:
```bash
cd backend && node server.js
```

In another terminal:
```bash
cd frontend && npm run dev
```

5. Open [http://localhost:5174](http://localhost:5174)

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/employees | Get all employees |
| POST | /api/employees | Add a new employee |
| PATCH | /api/employees/:id | Update employee details |
| DELETE | /api/employees/:id | Delete an employee |
| GET | /api/attendance | Get attendance records |
| POST | /api/attendance | Mark attendance |
