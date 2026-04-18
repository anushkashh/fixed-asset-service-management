# Fixed Asset Service Management

Android + Spring Boot application for managing fixed asset complaints with role-based access and a full audit trail.

## Roles
| Role | Access |
|------|--------|
| Superadmin | Complaint Log + History (own data) |
| Dept Head | Submitted + Active + History (dept data) + email alerts |
| Technician | Active tab only (assigned tickets) |

## Complaint Lifecycle
Open → Assigned → Work In Progress → Escalated → Closed  
Every transition requires a mandatory remark and auto-records a timestamp.

## Tech Stack
Android (Java) · Spring Boot · MySQL · RBAC · Email Notifications

## Database Tables
`fixedasset` · `facomplaintlog` · `fadepartment` · `fauser` · `fauserrole` · `farole`
