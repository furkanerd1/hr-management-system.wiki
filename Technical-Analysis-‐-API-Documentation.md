## Overview

This section documents the REST API endpoints for the HR Management System project. Each endpoint includes the HTTP method, URL path, a brief description, the roles authorized to access it, and example request bodies where applicable.

---

## 1. Authentication

| Method | Endpoint           | Description           | Roles            | Request Body Example                                 |
|--------|--------------------|-----------------------|------------------|----------------------------------------------------|
| POST   | /api/auth/login    | User login            | All              | `{ "email": "user@example.com", "password": "123" }`|
| POST   | /api/auth/logout   | User logout           | Authenticated    | -                                                  |
| POST   | /api/auth/register | Register new user     | HR               | `{ "firstName": "...", "lastName": "...", "email": "...", "password": "...", "role": "EMPLOYEE" }` |

---

## 2. Employee Management

| Method | Endpoint             | Description           | Roles                  | Request Body Example                                               |
|--------|----------------------|-----------------------|------------------------|------------------------------------------------------------------|
| GET    | /api/employees       | List all employees    | HR, MANAGER            | -                                                                |
| GET    | /api/employees/{id}  | Get single employee   | HR, MANAGER, Employee (self) | -                                                        |
| POST   | /api/employees       | Create employee       | HR                     | `{ "firstName": "...", "lastName": "...", "email": "...", "departmentId": "...", ... }` |
| PUT    | /api/employees/{id}  | Update employee       | HR, MANAGER (self)     | `{ "phoneNumber": "...", "address": "..." }`                     |
| DELETE | /api/employees/{id}  | Delete employee       | HR                     | -                                                                |

---

## 3. Department Management

| Method | Endpoint              | Description           | Roles                  | Request Body Example             |
|--------|-----------------------|-----------------------|------------------------|--------------------------------|
| GET    | /api/departments      | List all departments  | HR, MANAGER            | -                              |
| POST   | /api/departments      | Create department     | HR                     | `{ "name": "IT", "description": "..." }` |
| PUT    | /api/departments/{id} | Update department     | HR                     | `{ "name": "IT","description": "..." }`     |
| DELETE | /api/departments/{id} | Delete department     | HR                     | -                              |

---

## 4. Attendance Tracking

| Method | Endpoint             | Description              | Roles                  | Request Body Example                                  |
|--------|----------------------|--------------------------|------------------------|-----------------------------------------------------|
| GET    | /api/attendances     | List attendance records  | HR, MANAGER            | -                                                   |
| POST   | /api/attendances     | Create attendance record | Employee               | `{ "date": "2025-08-11", "checkInTime": "09:00", "checkOutTime": "18:00" }` |

---

## 5. Leave Requests

| Method | Endpoint            | Description               | Roles                  | Request Body Example                                                    |
|--------|---------------------|---------------------------|------------------------|-----------------------------------------------------------------------|
| GET    | /api/leaves         | List leave requests       | HR, MANAGER            | -                                                                     |
| POST   | /api/leaves         | Create leave request      | Employee               | `{ "leaveType": "VACATION", "startDate": "2025-08-20", "endDate": "2025-08-25", "reason": "Vacation" }` |
| PUT    | /api/leaves/{id}    | Approve or reject leave   | HR, MANAGER            | `{ "status": "APPROVED" }`                                            |

---

## 6. Salary Management

| Method | Endpoint            | Description               | Roles                  | Request Body Example                          |
|--------|---------------------|---------------------------|------------------------|----------------------------------------------|
| GET    | /api/salaries       | List salaries             | HR                     | -                                            |
| POST   | /api/salaries       | Create salary record      | HR                     | `{ "employeeId": "...", "baseSalary": 5000, "bonus": 500 }`          |

---

## 7. Performance Reviews

| Method | Endpoint            | Description               | Roles                  | Request Body Example                           |
|--------|---------------------|---------------------------|------------------------|-----------------------------------------------|
| GET    | /api/reviews        | List performance reviews  | HR, MANAGER            | -                                             |
| POST   | /api/reviews        | Create performance review | MANAGER                | `{ "employeeId": "...", "rating": 4, "comments": "Good job" }`      |

---

## 8. Notifications

| Method | Endpoint              | Description              | Roles                  | Request Body Example          |
|--------|-----------------------|--------------------------|------------------------|------------------------------|
| GET    | /api/notifications    | List user notifications  | All authenticated users| -                            |
| PUT    | /api/notifications/{id} | Mark notification as read| All authenticated users| `{ "isRead": true }`          |

---

**Note:** Authorization will be enforced based on the role-based access control rules defined earlier.

