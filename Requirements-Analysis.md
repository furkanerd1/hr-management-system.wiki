# Requirements Analysis

## 1. Project Overview

The Human Resources Management System (HRMS) is designed to streamline the management of employees, departments, positions, attendance, leave requests, salaries, performance reviews, announcements, and notifications. The system provides role-based access control, secure authentication, and ensures proper authorization for all operations.

---

## 2. Functional Requirements

### 2.1 Authentication & Authorization
- User login, registration, logout, and password change.
- JWT-based authentication for all endpoints except login.
- Role-based access control: Employee, Manager, HR.

### 2.2 Employee Management
- Create, update, delete, and list employees.
- Employees can update their own profiles; HR and Managers can update any profile.
- Filter and paginate employee lists by:
  - First Name
  - Last Name
  - Email
  - Department
  - Position
  - Role
  - Status
- Display Fields:
  - Full Name
  - Email
  - Phone
  - Department Name
  - Position Title
  - Status
  - Role

### 2.3 Department Management
- CRUD operations for departments.
- Filter and paginate department lists by:
  - Name
  - Description
- Display Fields:
  - Department Name
  - Description
  - Created At / Updated At

### 2.4 Position Management
- CRUD operations for positions.
- Filter and paginate position lists by:
  - Title
  - Description
- Display Fields:
  - Title
  - Description
  - Created At / Updated At

### 2.5 Attendance Management
- Record daily check-in and check-out times.
- Manual attendance creation by HR/Manager.
- View attendance history:
  - Filter by date range.
  - Paginate results.
- Display Fields:
  - Employee Name
  - Department
  - Position
  - Date
  - Check-in Time
  - Check-out Time
  - Created At / Updated At

### 2.6 Leave Management
- Employees can create leave requests with:
  - Leave Type (Vacation, Sick, Unpaid, Maternity)
  - Start & End Dates
  - Reason
- Managers and HR can approve, reject, or cancel leave requests.
- Track leave status: Pending, Approved, Rejected.
- Display Fields:
  - Employee Name
  - Department
  - Position
  - Leave Type
  - Dates
  - Status
  - Approver Name
  - Created At / Updated At
- Filter and paginate leave requests by:
  - Leave Type
  - Status
  - Start/End Date Range

### 2.7 Salary Management
- HR can create, update, delete salary records.
- Employees can view their own salary history.
- Filter and paginate salary lists by:
  - Salary Range
  - Bonus Range
  - Effective Date Range
  - Search Term
- Display Fields:
  - Employee Name
  - Department
  - Position
  - Salary
  - Bonus
  - Total Salary
  - Effective Date
  - Created At / Updated At

### 2.8 Performance Review Management
- Managers and HR can create, update, delete performance reviews.
- Employees can view their own reviews.
- Filter and paginate performance reviews by:
  - Reviewer
  - Rating Range
  - Review Date Range
- Display Fields:
  - Employee Name
  - Reviewer Name
  - Department
  - Position
  - Rating
  - Comments
  - Review Date
  - Created At / Updated At

### 2.9 Announcements & Notifications
- HR can create announcements.
- Employees can view announcements.
- Notifications:
  - Automatically sent for leave request updates.
  - Users can mark notifications as read or delete them.
- Filter and paginate notifications and announcements.
- Display Fields:
  - Title / Message
  - Type (General, Holiday, Policy, Event)
  - Created At
  - Created By
  - Read Status

---

## 3. User Roles and Permissions

- **Employee:**  
  - View and update personal information.  
  - Submit leave requests.  
  - View attendance, salary, performance, and notifications.  

- **Manager:**  
  - Approve/reject leave requests.  
  - Submit performance reviews.  
  - View team attendance, leave, and performance.  

- **HR Manager:**  
  - Full access to all modules (Employee, Department, Position, Attendance, Leave, Salary, Performance, Announcements).  
  - Manage roles and permissions.  
  - Approve/reject leave, update salaries, manage notifications.

---

## 4. Additional Notes

- System must enforce data integrity and security at all times.
- Pagination and filtering are mandatory for list endpoints.
- Status changes in leave, attendance, or performance modules should trigger appropriate notifications.
- All sensitive operations (like salary or leave approval) must be secured with role-based authorization.
