# Job Portal — Backend API

> ⚠️ Frontend is still a work in progress. But the backend is fully done and tested through Postman, so documenting it separately here.

---

## What this is

A Spring Boot REST API for a job portal — built over  1 month. It handles everything: auth with JWT, job posting and search, applying to jobs, file uploads, email verification, admin stuff, and more. All 30+ endpoints are working and tested.

Stack: Java + Spring Boot + Spring Security + MySQL + JPA/Hibernate

---

## Project structure (backend only)

```
backend/
├── pom.xml
└── src/main/java/com/jobportal/
    ├── JobportalApplication.java
    ├── config/
    │   ├── SecurityConfig.java       ← JWT + role-based access
    │   └── DataSeeder.java           ← seeds demo data on first run
    ├── controller/
    │   ├── HelloController.java      ← /hello, /health (sanity check)
    │   ├── AuthController.java       ← register, login, verify, reset password
    │   ├── JobController.java        ← full CRUD + search + filter + pagination
    │   ├── ApplicationController.java← apply, view, update status, withdraw
    │   ├── UserController.java       ← profile, resume/photo upload, saved jobs, notifications
    │   └── AdminController.java      ← stats, user management
    ├── dto/                          ← request & response DTOs
    ├── exception/
    │   └── GlobalExceptionHandler.java
    ├── model/
    │   ├── User.java
    │   ├── Job.java
    │   ├── Application.java
    │   └── Notification.java
    ├── repository/                   ← JPA repos
    ├── security/
    │   ├── JwtUtil.java
    │   ├── JwtAuthFilter.java
    │   └── UserDetailsServiceImpl.java
    └── service/                      ← all business logic lives here
```

---

## Getting it running

### 1. Create the database

```sql
CREATE DATABASE IF NOT EXISTS jobportal_db;
```

### 2. Set your MySQL password

Open `src/main/resources/application.properties` and update:

```properties
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

### 3. Run it

```bash
cd backend
mvn spring-boot:run
```

On first run, `DataSeeder` kicks in and populates the DB with demo users and jobs automatically. Nothing extra needed.

### 4. Quick check

```
GET  http://localhost:8080/hello
GET  http://localhost:8080/health
```

If these respond, everything's up.

---

## Demo accounts (auto-seeded)

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@jobportal.com | admin123 |
| Employer | hr@techcorp.com | employer123 |
| Job Seeker | rahul@gmail.com | seeker123 |

---

## API Endpoints

### Auth

```
POST /api/auth/register          → create account (role: ADMIN / EMPLOYER / SEEKER)
POST /api/auth/login             → returns JWT token
GET  /api/auth/verify-email      → email verification (token as query param)
POST /api/auth/forgot-password   → sends reset link to email
POST /api/auth/reset-password    → set new password using reset token
```

### Jobs — public (no token needed)

```
GET  /api/jobs                   → all jobs, paginated (?page=0&size=10)
GET  /api/jobs/{id}              → single job detail (also increments view count)
GET  /api/jobs/search?q=java     → keyword search
GET  /api/jobs/filter            → filter by category, type, location
```

### Jobs — employer only

```
POST   /api/jobs                 → post a new job
PUT    /api/jobs/{id}            → edit your job
DELETE /api/jobs/{id}            → delete your job
GET    /api/jobs/my-jobs         → view all jobs you've posted
```

### Applications

```
POST   /api/applications                   → apply to a job (seeker)
GET    /api/applications/my                → my applications (seeker)
GET    /api/applications/job/{id}          → applications for a specific job (employer)
GET    /api/applications/employer          → all applications across your jobs (employer)
PATCH  /api/applications/{id}/status       → update status: PENDING / REVIEWED / SHORTLISTED / REJECTED (employer)
DELETE /api/applications/{id}             → withdraw application (seeker)
```

### User Profile

```
GET    /api/users/me                          → my profile
PUT    /api/users/me                          → update profile
POST   /api/users/resume                      → upload resume (PDF only)
POST   /api/users/photo                       → upload profile photo
GET    /api/users/saved-jobs                  → list of saved jobs
POST   /api/users/saved-jobs/{id}             → toggle save/unsave a job
GET    /api/users/notifications               → my notifications
PATCH  /api/users/notifications/read-all      → mark all as read
```

### Admin

```
GET    /api/admin/stats          → total users, jobs, applications, etc.
GET    /api/users                → all users (admin only)
DELETE /api/users/{id}           → remove a user (admin only)
```

---

## How to test protected endpoints (Postman)

1. `POST /api/auth/login` with:
   ```json
   {
     "email": "rahul@gmail.com",
     "password": "seeker123"
   }
   ```
2. Copy the `token` from the response
3. In Postman, add a header:
   ```
   Authorization: Bearer <your_token>
   ```
4. Hit any protected endpoint — e.g. `GET /api/users/me`

---

## Email setup (optional)

Email features are used for verification and password reset. If you skip this, the app still works fine — email stuff is just silently skipped.

To enable it, set up a Gmail App Password:
1. Google Account → Security → 2-Step Verification → App Passwords
2. Generate one for "Mail"
3. Add to `application.properties`:

```properties
spring.mail.username=your@gmail.com
spring.mail.password=your-app-password
```

---

## What was built day by day steps

| Steps | What I did |
|-----|------------|
|  1 | Project setup, `/hello`, `/health` |
|  2 | User model + register API |
|  3 | Job model + full CRUD |
|  4 | JWT login + Spring Security filter chain |
|  5 | Role-based access control + global exception handler |
|  6 | Pagination on job listing |
|  7 | Search and filter endpoints |
|  8 | Application system (apply, view, update status, withdraw) |
|  9 | Saved jobs + user profile endpoints |
| 10 | File upload — resume (PDF) and profile photo |
| 11 | View count tracking + job deadline field |
| 12 | Email verification + in-app notifications |
| 13 | Forgot password + reset password flow |
| 14 | Admin dashboard with platform stats |
| 15 | DataSeeder — auto-populates demo data on startup |s
