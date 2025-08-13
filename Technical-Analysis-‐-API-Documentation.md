## Overview
This document describes the REST API endpoints for the HR Management System (HRMS). Each endpoint includes HTTP method, URL path, allowed roles, and example request bodies. Role-based access control must be enforced in backend.

---

## 1. Authentication

| Method | Endpoint             | Description  | Roles        | Request Body Example |
|--------|--------------------|-------------|-------------|--------------------|
| POST   | /api/auth/login     | User login  | All         | `{ "email": "user@example.com", "password": "123" }` |
| POST   | /api/auth/logout    | User logout | Authenticated | - |
| POST   | /api/auth/register  | Register new user | HR Manager | `{ "firstName": "...", "lastName": "...", "email": "...", "password": "...", "role": "EMPLOYEE" }` |

---

## 2. User Management

| Method | Endpoint             | Description       | Roles        | Request Body Example |
|--------|--------------------|-----------------|-------------|--------------------|
| GET    | /api/users          | List all users   | HR Manager  | - |
| GET    | /api/users/{id}     | Get user details | HR Manager, User (self) | - |
| POST   | /api/users          | Create user      | HR Manager  | `{ "username": "...", "email": "...", "password": "...", "role": "EMPLOYEE" }` |
| PUT    | /api/users/{id}     | Update user      | HR Manager, User (self) | `{ "email": "...", "password": "...", "role": "MANAGER" }` |
| DELETE | /api/users/{id}     | Delete user      | HR Manager  | - |

---

## 3. Department Management

| Method | Endpoint             | Description       | Roles        | Request Body Example |
|--------|--------------------|-----------------|-------------|--------------------|
| GET    | /api/departments    | List all departments | All Roles | - |
| GET    | /api/departments/{id} | Get department by ID | All Roles | - |
| POST   | /api/departments    | Create department | HR Manager | `{ "name": "IT", "description": "..." }` |
| PUT    | /api/departments/{id} | Update department | HR Manager | `{ "name": "IT", "description": "..." }` |
| DELETE | /api/departments/{id} | Delete department | HR Manager | - |

---

## 4. Position Management

| Method | Endpoint           | Description       | Roles        | Request Body Example |
|--------|------------------|-----------------|-------------|--------------------|
| GET    | /api/positions    | List all positions | All Roles | - |
| GET    | /api/positions/{id} | Get position by ID | All Roles | - |
| POST   | /api/positions    | Create position  | HR Manager  | `{ "title": "...", "description": "..." }` |
| PUT    | /api/positions/{id} | Update position | HR Manager  | `{ "title": "...", "description": "..." }` |
| DELETE | /api/positions/{id} | Delete position | HR Manager  | - |

---

## 5. Attendance Tracking

| Method | Endpoint           | Description       | Roles        | Request Body Example |
|--------|------------------|-----------------|-------------|--------------------|
| GET    | /api/attendances  | List attendance records | Employee, Manager, HR | - |
| POST   | /api/attendances  | Create attendance record | Employee | `{ "date": "2025-08-11", "checkInTime": "09:00", "checkOutTime": "18:00" }` |

---

## 6. Leave Management

| Method | Endpoint           | Description       | Roles        | Request Body Example |
|--------|------------------|-----------------|-------------|--------------------|
| GET    | /api/leaves       | List leave requests | HR, Manager | - |
| POST   | /api/leaves       | Create leave request | Employee | `{ "leaveType": "VACATION", "startDate": "2025-08-20", "endDate": "2025-08-25", "reason": "Vacation" }` |
| PUT    | /api/leaves/{id}  | Approve/Reject leave | HR, Manager | `{ "status": "APPROVED" }` |

---

## 7. Salary Management

| Method | Endpoint           | Description       | Roles        | Request Body Example |
|--------|------------------|-----------------|-------------|--------------------|
| GET    | /api/salaries     | List salaries    | HR Manager  | - |
| POST   | /api/salaries     | Create salary record | HR Manager | `{ "employeeId": "...", "baseSalary": 5000, "bonus": 500 }` |

---

## 8. Performance Reviews

| Method | Endpoint           | Description       | Roles        | Request Body Example |
|--------|------------------|-----------------|-------------|--------------------|
| GET    | /api/reviews      | List performance reviews | HR, Manager | - |
| POST   | /api/reviews      | Create performance review | Manager | `{ "employeeId": "...", "rating": 4, "comments": "Good job" }` |

---

## 9. Notifications

| Method | Endpoint           | Description       | Roles        | Request Body Example |
|--------|------------------|-----------------|-------------|--------------------|
| GET    | /api/notifications | List user notifications | All authenticated users | - |
| PUT    | /api/notifications/{id} | Mark notification as read | All authenticated users | `{ "isRead": true }` |

---

## Notes

- **Security & Authorization**: Passwords must be hashed. Role-based access must be enforced.  
- **Validation**: Request DTOs should validate fields properly.  
- **Pagination & Filtering**: Can be added later for list endpoints.  
- **Notifications**: Backend handles automated emails and reminders.

---
