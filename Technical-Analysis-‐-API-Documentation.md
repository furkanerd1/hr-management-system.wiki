# HR Management API Documentation

## 1. Authentication Management

| Method | Endpoint | Description | Roles | Request Body Example |
|--------|----------|-------------|-------|-----------------------|
| POST   | `/api/v1/auth/login` | Login an existing user | Public | `{ "email": "user@example.com", "password": "password123" }` |
| POST   | `/api/v1/auth/register` | Register a new HR user | HR | `{ "firstName": "John", "lastName": "Doe", "email": "john@example.com", "role": "HR", ... }` |
| POST   | `/api/v1/auth/logout` | Logout the current user | All authenticated users | - |
| POST   | `/api/v1/auth/change-password` | Change user's password | All authenticated users | `{ "email": "user@example.com", "oldPassword": "old123", "newPassword": "new456" }` |

---

## 2. Employee Management

| Method | Endpoint | Description | Roles | Request Body Example |
|--------|----------|-------------|-------|-----------------------|
| GET    | `/api/v1/employees` | Get all employees with pagination and filtering | HR, MANAGER | - |
| GET    | `/api/v1/employees/{id}` | Get single employee by ID | HR, MANAGER | - |
| PUT    | `/api/v1/employees/{id}` | Update employee's profile | HR, MANAGER (self) | `{ "firstName": "John", "lastName": "Doe", "phone": "+1234567890", ... }` |
| GET    | `/api/v1/employees/me` | Get current authenticated user's profile | All authenticated users | - |
| GET    | `/api/v1/employees/department/{id}` | Get all employees of a department | HR, MANAGER | - |

---

## 3. Department Management

| Method | Endpoint | Description | Roles | Request Body Example |
|--------|----------|-------------|-------|-----------------------|
| GET    | `/api/v1/departments` | Get all departments | All employees | - |
| GET    | `/api/v1/departments/{id}` | Get department by ID | All employees | - |
| POST   | `/api/v1/departments` | Create new department | HR | `{ "name": "Engineering", "description": "Tech department" }` |
| PUT    | `/api/v1/departments/{id}` | Update department | HR | `{ "name": "Updated Dept", "description": "Updated desc" }` |
| DELETE | `/api/v1/departments/{id}` | Delete department | HR | - |

---

## 4. Position Management

| Method | Endpoint | Description | Roles | Request Body Example |
|--------|----------|-------------|-------|-----------------------|
| GET    | `/api/v1/positions` | Get all positions | All employees | - |
| GET    | `/api/v1/positions/{id}` | Get position by ID | All employees | - |
| POST   | `/api/v1/positions` | Create new position | HR | `{ "title": "Developer", "description": "Software development" }` |
| PUT    | `/api/v1/positions/{id}` | Update position | HR | `{ "title": "Senior Developer", "description": "Updated" }` |
| DELETE | `/api/v1/positions/{id}` | Delete position | HR | - |

---

## 5. Salary Management

| Method | Endpoint | Description | Roles | Request Body Example |
|--------|----------|-------------|-------|-----------------------|
| GET    | `/api/v1/salaries` | Get all salaries | HR | - |
| POST   | `/api/v1/salaries` | Create new salary | HR | `{ "employeeId": "uuid", "salary": 5000, "bonus": 500, "effectiveDate": "2024-01-01" }` |
| GET    | `/api/v1/salaries/{id}` | Get salary by ID | HR | - |
| DELETE | `/api/v1/salaries/{id}` | Delete salary | HR | - |
| GET    | `/api/v1/salaries/my-history` | Get authenticated user's salary history | All employees | - |
| GET    | `/api/v1/salaries/employee/{id}` | Get employee's salary history by ID | HR, MANAGER | - |

---

## 6. Performance Review Management

| Method | Endpoint | Description | Roles | Request Body Example |
|--------|----------|-------------|-------|-----------------------|
| GET    | `/api/v1/performance-reviews` | Get all performance reviews | HR, MANAGER | - |
| POST   | `/api/v1/performance-reviews` | Create performance review | HR, MANAGER | `{ "employeeId": "uuid", "rating": 4, "comments": "Good work", "reviewDate": "2024-01-01" }` |
| GET    | `/api/v1/performance-reviews/{id}` | Get review by ID | HR, MANAGER | - |
| PATCH  | `/api/v1/performance-reviews/{id}` | Update review | HR, MANAGER | `{ "rating": 5, "comments": "Excellent work", "reviewDate": "2024-01-01" }` |
| DELETE | `/api/v1/performance-reviews/{id}` | Delete review | HR, MANAGER | - |
| GET    | `/api/v1/performance-reviews/my-reviews` | Get authenticated user's reviews | All employees | - |
| GET    | `/api/v1/performance-reviews/employee/{id}` | Get performance history for a specific employee | HR, MANAGER | - |

---

## 7. Leave Request Management

| Method | Endpoint | Description | Roles | Request Body Example |
|--------|----------|-------------|-------|-----------------------|
| GET    | `/api/v1/leaves` | Get all leave requests | HR, MANAGER | - |
| POST   | `/api/v1/leaves` | Create leave request | All employees | `{ "leaveType": "VACATION", "startDate": "2024-01-01", "endDate": "2024-01-05", "reason": "Vacation" }` |
| GET    | `/api/v1/leaves/{id}` | Get leave request by ID | HR, MANAGER | - |
| PATCH  | `/api/v1/leaves/{id}` | Edit leave request | Requester (unapproved only) | `{ "startDate": "2024-01-02", "endDate": "2024-01-06", "reason": "Updated" }` |
| DELETE | `/api/v1/leaves/{id}` | Cancel leave request | Requester (unapproved only) | - |
| PATCH  | `/api/v1/leaves/{id}/approve` | Approve leave request | HR, MANAGER | - |
| PATCH  | `/api/v1/leaves/{id}/reject` | Reject leave request | HR, MANAGER | - |
| GET    | `/api/v1/leaves/my-requests` | Get authenticated user's leave requests | All employees | - |
| GET    | `/api/v1/leaves/{employeeId}/balance` | Get leave balance for a specific employee | HR, MANAGER | - |
| GET    | `/api/v1/leaves/my-balance` | Get authenticated user's leave balance | All employees | - |

---

## 8. Attendance Management

| Method | Endpoint | Description | Roles | Request Body Example |
|--------|----------|-------------|-------|-----------------------|
| GET    | `/api/v1/attendance` | List all attendance records | HR, MANAGER | - |
| GET    | `/api/v1/attendance/{id}` | Get attendance by ID | HR, MANAGER | - |
| POST   | `/api/v1/attendance/check-in` | Check-in for today | Employee (self) | - |
| POST   | `/api/v1/attendance/check-out` | Check-out for today | Employee (self) | - |
| POST   | `/api/v1/attendance/manual` | Create manual attendance | HR, MANAGER | `{ "employeeId": "uuid", "date": "2024-01-01", "checkInTime": "09:00", "checkOutTime": "17:00" }` |
| PATCH  | `/api/v1/attendance/{id}` | Update attendance | HR, MANAGER | `{ "checkInTime": "08:30", "checkOutTime": "17:30" }` |
| DELETE | `/api/v1/attendance/{id}` | Delete attendance | HR, MANAGER | - |
| GET    | `/api/v1/attendance/my-attendance` | Get authenticated user's attendance records | All employees | - |
| GET    | `/api/v1/attendance/employee/{id}` | Get attendance history for a specific employee | HR, MANAGER | - |

---

## 9. Announcements & Notifications

| Method | Endpoint | Description | Roles | Request Body Example |
|--------|----------|-------------|-------|-----------------------|
| GET    | `/api/v1/announcements` | Get all announcements | All employees | - |
| POST   | `/api/v1/announcements` | Create new announcement | HR | `{ "title": "Holiday Notice", "content": "Office closed", "type": "HOLIDAY" }` |
| GET    | `/api/v1/notifications/my-notifications` | Get my notifications | All employees | - |
| PATCH  | `/api/v1/notifications/{id}/read` | Mark notification as read | All employees | - |
| PATCH  | `/api/v1/notifications/read-all` | Mark all notifications as read | All employees | - |
| DELETE | `/api/v1/notifications/{id}` | Delete a notification | All employees | - |

---

## Authentication

All endpoints (except login) require JWT authentication.  
Include the token in the **Authorization header**:  



---

## Pagination Parameters

Most list endpoints support pagination with the following query parameters:

- `page` (default: 0)  
- `size` (default: 10, max: 100)  
- `sortBy` (varies by endpoint)  
- `sortDirection` (asc/desc)  
- `filterRequest` (JSON string with filtering criteria)

---

## Response Format

All endpoints return responses in the following format:

```json
{
  "success": true,
  "message": "Operation successful",
  "data": { /* single item */ },
  "timestamp": "2024-01-01T10:00:00Z"
}

{
  "success": true,
  "message": "Operation successful",
  "data": {
    "data": [ /* array of items */ ],
    "total": 100,
    "page": 0,
    "size": 10,
    "totalPages": 10,
    "hasNext": true,
    "hasPrevious": false
  },
  "timestamp": "2024-01-01T10:00:00Z"
}
