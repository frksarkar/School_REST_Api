# School Management REST API

A role-based REST API for managing a school's academic operations — academic years and terms, class levels, programs, subjects, year groups, teachers, students, exams, questions and exam results. Built with **Node.js**, **Express**, **MongoDB** and **JWT authentication**.

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-4-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

## Features

- **Role-based access control** — separate authentication and authorisation flows for **admins**, **teachers** and **students**.
- **JWT authentication** — passwords are hashed with `bcrypt`, and protected routes require a `Bearer` token with a one-day expiry.
- **Admin management** — register and log in admins; suspend, unsuspend, withdraw or unwithdraw teachers; publish and unpublish exams.
- **Academic structure** — full CRUD for academic years, academic terms, class levels, programs, subjects and year groups.
- **Staff & students** — admins register and manage teachers and students; teachers and students can view and update their own profiles.
- **Exams & questions** — teachers create, read, update and delete exams, attach questions to exams, and admins publish exams.
- **Exam results** — students can take exams and view their own results once published; admins publish results and list all results.
- **Consistent API responses** — standard `{ status, message, data }` responses, pagination helpers and centralised error handling.

## Tech Stack

| Layer            | Technologies                                                |
| ---------------- | ----------------------------------------------------------- |
| **Runtime**      | Node.js                                                     |
| **Framework**    | Express 4                                                   |
| **Database**     | MongoDB with Mongoose 8                                     |
| **Authentication** | `jsonwebtoken`, `bcrypt`                                  |
| **Configuration**| `dotenv`                                                    |
| **Logging**      | `morgan` HTTP request logger                                |
| **Dev Tooling**  | `nodemon`                                                   |

## Project Structure

```text
School_REST_Api/
├── app/
│   └── app.js                 # Express app, middleware and route mounting
├── config/
│   └── dbConnection.js        # MongoDB connection helper
├── controller/
│   ├── common.js              # Shared listing / response helpers
│   ├── academic/              # Academic year, term, class level, program, subject, year group, exam, question, result
│   └── staff/                 # Admin, teacher and student controllers
├── middlewares/
│   ├── authHandler.js         # JWT verification and role restriction
│   ├── defaultHandler.js      # Response / pagination defaults
│   └── errorHandler.js        # 404 and error handlers
├── module/
│   ├── academic/              # Mongoose models for academic entities
│   └── staff/                 # Mongoose models for admins, teachers and students
├── routes/
│   ├── academic/              # Routers mounted under /api/v1/*
│   └── staff/
├── utils/
│   ├── helper.js              # Token, password and helper utilities
│   └── pagination.js          # Pagination helpers
├── defaultValue.js            # Application defaults (token expiry, grading values, etc.)
├── server.js                  # HTTP server entry point
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- MongoDB running locally or a MongoDB Atlas cluster

### 1. Clone the repository

```bash
git clone https://github.com/frksarkar/School_REST_Api.git
cd School_REST_Api
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=3000
MONGODB_URL=mongodb://localhost:27017/school-management
JWT_SECRET_KEY=your_jwt_secret
```

| Variable         | Purpose                                                                 |
| ---------------- | ----------------------------------------------------------------------- |
| `PORT`           | Port the API listens on (default `3000`)                                |
| `MONGODB_URL`    | MongoDB connection string                                               |
| `JWT_SECRET_KEY` | Secret used to sign and verify JWTs — set a strong value in production |

### 4. Run the server

```bash
npm start          # node server.js
# or, for auto-reload during development
npm run server     # nodemon server
```

The API is served at **`http://localhost:3000/api/v1`**.

## Authentication

Protected endpoints expect the token in the `Authorization` header:

```http
Authorization: Bearer <token>
```

Tokens are returned by:

- `POST /api/v1/admins/login`
- `POST /api/v1/teachers/login`
- `POST /api/v1/students/login`

### Quick start with curl

```bash
# 1. Create the first admin
curl -X POST http://localhost:3000/api/v1/admins/register \
  -H "Content-Type: application/json" \
  -d '{"name":"School Admin","email":"admin@example.com","password":"secret123"}'

# 2. Log in and copy the token from the response
curl -X POST http://localhost:3000/api/v1/admins/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"secret123"}'

# 3. Call a protected endpoint
curl http://localhost:3000/api/v1/programs \
  -H "Authorization: Bearer <token>"
```

## API Endpoints

All routes are prefixed with **`/api/v1`**.

### Staff & auth

| Resource           | Access                               | Routes                                                                                                                                                                                                 |
| ------------------ | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Admins**         | Public: `POST /register`, `POST /login` | **Admin:** `GET /`, `GET /profile`, `PUT /update`, `DELETE /:id`, `PUT /suspend/teacher/:id`, `PUT /unsuspend/teacher/:id`, `PUT /withdrawn/teacher/:id`, `PUT /unwithdrawn/teacher/:id`, `PUT /publish/exam/:id`, `PUT /unpublish/exam/:id` |
| **Teachers**       | Public: `POST /login`                | **Teacher:** `GET /profile`, `PUT /update/profile` · **Admin:** `GET /`, `GET /admin/:teacherId`, `PUT /admin/:teacherId`, `POST /admin/register`, `DELETE /admin/:teacherId`                          |
| **Students**       | Public: `POST /login`                | **Student:** `GET /profile`, `GET /result/:examId`, `PUT /update/profile`, `POST /exam/:examId` · **Admin:** `GET /`, `GET /admin/:studentId`, `PUT /admin/:studentId`, `POST /admin/register`, `DELETE /admin/:studentId` |

### Academic resources (admin unless noted)

| Resource            | Base path                  | Routes                                                                                                      |
| ------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Academic years**  | `/academic-years`          | `GET /`, `POST /`, `GET /:id`, `PUT /:id`, `DELETE /:id`                                                    |
| **Academic terms**  | `/academic-terms`          | `GET /`, `POST /`, `GET /:id`, `PUT /:id`, `DELETE /:id`                                                    |
| **Class levels**    | `/class-levels`            | `GET /`, `POST /`, `GET /:id`, `PUT /:id`, `DELETE /:id`                                                    |
| **Programs**        | `/programs`                | `GET /`, `POST /`, `GET /:id`, `PUT /:id`, `DELETE /:id`                                                    |
| **Subjects**        | `/subjects`                | `GET /`, `POST /:programId`, `GET /:id`, `PUT /:id`, `DELETE /:id/:programId`                               |
| **Year groups**     | `/year-groups`             | `GET /`, `POST /`, `GET /:id`, `PUT /:id`, `DELETE /:id`                                                    |
| **Exams**           | `/exams`                   | **Teacher:** `GET /`, `POST /create`, `GET /:id`, `PUT /:id`, `DELETE /:id` · **Admin:** `PUT /publish/:examId` |
| **Questions**       | `/questions`               | **Teacher:** `GET /`, `POST /:examId`, `GET /:id`, `PUT /:id`, `DELETE /:examId/:questionId`                 |
| **Exam results**    | `/exam/results`            | **Admin:** `GET /`, `PUT /publish/:examId`                                                                  |

## How It Works

1. `server.js` loads environment variables, starts the HTTP server and connects to MongoDB.
2. `app/app.js` mounts JSON parsing, default handlers and one router per resource under `/api/v1`.
3. `middlewares/authHandler.js` verifies the JWT and restricts each route to the required role (`admin`, `teacher` or `student`).
4. Controllers validate input, apply business rules (for example, password hashing, exam publishing and result visibility) and return JSON responses.
5. `utils/helper.js` and `defaultValue.js` provide shared token, password, grading and pagination defaults.

## Notes & Limitations

- No automated tests or OpenAPI/Swagger specification are included.
- Tokens expire after one day (`adminJwtExpiration`, `teacherJwtExpiration`, `studentJwtExpiration` in `defaultValue.js`).
- `defaultValue.js` contains development fallbacks; always provide your own `MONGODB_URL` and a strong `JWT_SECRET_KEY` in `.env` for real deployments.
- There is no refresh-token flow — clients should log in again after a token expires.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a pull request

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Omar Faruk Sarkar** — Full-Stack Engineer

- GitHub: [@frksarkar](https://github.com/frksarkar)
- Portfolio: [frksarkar.com](https://www.frksarkar.com)
- LinkedIn: [frk-sarkar](https://www.linkedin.com/in/frk-sarkar/)
- Email: [frksarkar1@gmail.com](mailto:frksarkar1@gmail.com)
