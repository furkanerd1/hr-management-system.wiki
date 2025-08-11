# Detailed Requirements & Access Control

## 1. User Management

| Operation       | Fields                           | Allowed Roles          | Description                                 |
|-----------------|---------------------------------|-----------------------|---------------------------------------------|
| Create User     | username, password, role, email | HR Manager            | HR Manager can create new users.            |
| Update User     | email, password, role            | HR Manager, User (self) | Users can update their own passwords and email; HR Manager can update roles. |
| Delete User     | userId                          | HR Manager            | HR Manager can delete users.                 |
| Read User       | userId                         | All Roles             | All users can view user info (self or team as allowed). |

## 2. Department Management

| Operation       | Fields           | Allowed Roles | Description                    |
|-----------------|------------------|---------------|--------------------------------|
| Create Dept     | name, description| HR Manager    | Only HR Manager can create departments. |
| Update Dept     | name, description| HR Manager    | Only HR Manager can update.     |
| Delete Dept     | deptId           | HR Manager    | Only HR Manager can delete.     |
| Read Dept       | deptId           | All Roles     | All roles can view departments. |

## 3. Position Management

| Operation       | Fields           | Allowed Roles | Description                     |
|-----------------|------------------|---------------|---------------------------------|
| Create Position | title, description| HR Manager    | Only HR Manager can create positions. |
| Update Position | title, description| HR Manager    | Only HR Manager can update positions. |
| Delete Position | positionId       | HR Manager    | Only HR Manager can delete positions. |
| Read Position   | positionId       | All Roles     | All roles can view positions.   |

## 4. Attendance Tracking

| Operation       | Fields                | Allowed Roles   | Description                               |
|-----------------|-----------------------|-----------------|-------------------------------------------|
| Record Attendance | checkInTime, checkOutTime | Employee, Manager, HR | Employees can record their attendance; managers and HR can view all records. |
| View Attendance  | employeeId, dateRange | Employee, Manager, HR | View attendance records.                   |

## 5. Leave Management

| Operation        | Fields             | Allowed Roles   | Description                               |
|------------------|--------------------|-----------------|-------------------------------------------|
| Create Leave     | startDate, endDate, type, reason | Employee       | Employees can request leave.               |
| Approve/Reject Leave | leaveId, status   | Manager, HR     | Managers and HR approve or reject requests. |
| View Leave Status| employeeId         | Employee, Manager, HR | View leave requests and statuses.         |

## 6. Salary Management

| Operation       | Fields             | Allowed Roles | Description                           |
|-----------------|--------------------|---------------|-------------------------------------|
| Manage Salary   | employeeId, amount, effectiveDate | HR Manager  | HR can update and view salary details. |
| View Salary     | employeeId         | Employee, HR  | Employees can view their own salary. |

## 7. Performance Evaluation

| Operation        | Fields                 | Allowed Roles | Description                             |
|------------------|------------------------|---------------|---------------------------------------|
| Submit Review    | employeeId, rating, comments | Manager       | Managers can submit reviews.            |
| View Review      | employeeId             | Employee, Manager | Employees can view their own reviews.  |

## 8. Security & Authorization

- Passwords must be stored securely (hashed and salted).  
- Role-based access control must be enforced for all endpoints.  
- Authentication mechanisms should prevent unauthorized access.  

## 9. Notifications

- Automated emails should be sent on leave request creation, approval, and rejection.  
- Reminders before leave start and end dates.  
- Role-based dashboard notifications.  
