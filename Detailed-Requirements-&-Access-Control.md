# Detailed Requirements & Access Control

## 1. User Management

| Operation       | Fields                           | Allowed Roles          | Description                                 |
|-----------------|---------------------------------|-----------------------|---------------------------------------------|
| Create User     | firstName, lastName, email, role, departmentId, positionId, managerId, status | HR Manager            | HR Manager can create new employees.        |
| Update User     | firstName, lastName, phone, address, departmentId, positionId, managerId, status | HR Manager, Manager, Employee (self) | Employees can update their own profile; HR and Managers can update any employee's profile. |
| Delete User     | employeeId                        | HR Manager            | HR Manager can delete employees.            |
| Read User       | employeeId                        | HR Manager, Manager, Employee (self) | HR/Manager can view any employee; employees can view their own profile. |

---

## 2. Department Management

| Operation       | Fields           | Allowed Roles | Description                    |
|-----------------|-----------------|---------------|--------------------------------|
| Create Dept     | name, description| HR Manager    | Only HR Manager can create departments. |
| Update Dept     | name, description| HR Manager    | Only HR Manager can update departments. |
| Delete Dept     | departmentId     | HR Manager    | Only HR Manager can delete departments. |
| Read Dept       | departmentId     | All Roles     | All roles can view department information. |
| List Departments| name, description, searchTerm | All Roles | Filter, sort, and paginate department list. |

---

## 3. Position Management

| Operation       | Fields           | Allowed Roles | Description                     |
|-----------------|-----------------|---------------|---------------------------------|
| Create Position | title, description| HR Manager    | Only HR Manager can create positions. |
| Update Position | title, description| HR Manager    | Only HR Manager can update positions. |
| Delete Position | positionId       | HR Manager    | Only HR Manager can delete positions. |
| Read Position   | positionId       | All Roles     | All roles can view position information. |
| List Positions  | title, description, searchTerm | All Roles | Filter, sort, and paginate position list. |

---

## 4. Attendance Tracking

| Operation         | Fields                | Allowed Roles            | Description                               |
|------------------|---------------------|-------------------------|-------------------------------------------|
| Check-in          | employeeId, date     | Employee (self)         | Employees can record check-in.            |
| Check-out         | employeeId, date     | Employee (self)         | Employees can record check-out.           |
| Manual Attendance | employeeId, date, checkInTime, checkOutTime | HR, Manager           | HR/Managers can create or update manual attendance records. |
| View Attendance   | employeeId, dateRange | Employee, Manager, HR   | Employees view their own attendance; HR/Managers can view any employee. |
| Update Attendance | checkInTime, checkOutTime | HR, Manager           | Update existing attendance record.        |
| Delete Attendance | attendanceId         | HR, Manager             | Delete an attendance record.              |

---

## 5. Leave Management

| Operation           | Fields                              | Allowed Roles          | Description                                         |
|--------------------|-------------------------------------|-----------------------|-----------------------------------------------------|
| Create Leave       | startDate, endDate, leaveType, reason | Employee              | Employees can submit leave requests.               |
| Approve/Reject Leave | leaveId, status                     | Manager, HR           | Managers and HR can approve or reject leave requests. |
| Edit Leave         | leaveId, startDate, endDate, reason  | Employee (unapproved only) | Employees can edit unapproved leave requests.      |
| Cancel Leave       | leaveId                               | Employee (unapproved only) | Employees can cancel unapproved leave requests.    |
| View Leave Status  | employeeId                            | Employee, Manager, HR | View leave requests and status.                    |
| List Leaves        | leaveType, status, dateRange, searchTerm | Manager, HR         | Filter, sort, and paginate leave requests.         |

---

## 6. Salary Management

| Operation       | Fields                        | Allowed Roles          | Description                           |
|-----------------|-------------------------------|-----------------------|-------------------------------------|
| Create Salary   | employeeId, salary, bonus, effectiveDate | HR Manager            | HR can create new salary records.    |
| Update Salary   | employeeId, salary, bonus, effectiveDate | HR Manager            | HR can update existing salary records. |
| Delete Salary   | salaryId                       | HR Manager            | HR can delete salary records.        |
| View Salary     | employeeId                     | Employee (self), HR Manager | Employees can view their own salaries; HR can view any employee's salary. |
| List Salaries   | filterRequest (min/max salary, bonus, effectiveDate, searchTerm) | HR Manager | Filter, sort, and paginate salary list. |

---

## 7. Performance Evaluation

| Operation       | Fields                        | Allowed Roles          | Description                           |
|-----------------|-------------------------------|-----------------------|-------------------------------------|
| Submit Review   | employeeId, rating, comments, reviewDate | Manager, HR           | Managers/HR can submit reviews.      |
| Update Review   | reviewId, rating, comments, reviewDate | Manager, HR           | Update an existing review.           |
| Delete Review   | reviewId                       | Manager, HR           | Delete a performance review.         |
| View Review     | employeeId                     | Employee (self), Manager, HR | Employees view their own reviews; Managers/HR view others. |
| List Reviews    | reviewerId, minRating, maxRating, reviewDateAfter, reviewDateBefore, searchTerm | HR, Manager | Filter, sort, and paginate performance reviews. |

---

## 8. Announcements & Notifications

| Operation       | Fields                       | Allowed Roles          | Description                                  |
|-----------------|------------------------------|-----------------------|----------------------------------------------|
| Create Announcement | title, content, type       | HR                    | HR can create announcements.                |
| View Announcements | page, size, sortBy, sortDirection | All employees       | List and paginate company announcements.    |
| Create Notification | message, type              | System / HR           | Automated notifications (leave, review, etc.) |
| Mark Notification Read | notificationId           | Employee (self)       | Mark a single notification as read.         |
| Mark All Notifications Read | -                  | Employee (self)       | Mark all notifications as read.             |
| Delete Notification | notificationId            | Employee (self)       | Delete a notification.                      |

---

## 9. Security & Authorization

- All endpoints require JWT authentication (except login).  
- Role-based access control enforced on all operations.  
- Passwords are securely hashed and salted.  
- Unauthorized access attempts must be blocked.  

---

## 10. Automation & Notifications

- Leave request creation, approval, or rejection triggers notifications.  
- Reminders are sent before leave start/end dates.  
- System-wide or role-based notifications displayed on dashboards.  
