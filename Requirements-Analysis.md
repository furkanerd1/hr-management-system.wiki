# Requirements Analysis

## 1. Project Overview

The Human Resources Management System (HRMS) aims to streamline the management of company employees, their departments, positions, attendance, leaves, salaries, and performance evaluations. It will provide role-based access control to ensure security and proper authorization.

## 2. Functional Requirements

### User Management
- Create, update, delete, and list users.
- Assign roles such as Employee, Manager, and HR Manager.
- Users can update their own passwords.

### Department Management
- Create, update, delete, and list departments.

### Position Management
- Create, update, delete, and list job positions.

### Attendance Tracking
- Record daily check-in and check-out times.
- View attendance records.

### Leave Management
- Employees can create leave requests.
- Managers and HR can approve or reject leave requests.
- Track leave status (Pending, Approved, Rejected).

### Salary Management
- Manage employee salary information.
- Update and view salary history.

### Performance Evaluation
- Managers can submit performance reviews.
- Employees can view their own performance results.

### Security & Authorization
- Secure authentication system.
- Role-based access control for all operations.
- Passwords stored securely (hashed).

### Notifications & Automation
- Automated email notifications for leave request status changes.
- Reminders sent before leave start/end dates.
- Role-based dashboards displaying relevant information.

## 3. User Roles and Permissions

- **Employee:**  
  - View and update personal information.  
  - Create leave requests.  
  - View attendance and performance.

- **Manager:**  
  - Approve or reject leave requests.  
  - Submit performance reviews.  
  - View team attendance and leave statuses.

- **HR Manager:**  
  - Full access to user, department, position, salary, attendance, and leave management.  
  - Manage roles and permissions.  

## 4. Additional Notes

- The system must ensure data integrity and security at all times.  
- This document represents high-level requirements and will be refined with detailed access control and business rules in later stages.
