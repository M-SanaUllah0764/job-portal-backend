# Job Portal — Backend API

REST API for a job portal application where users can browse job postings and employers can create them. It powers the companion React frontend in [job-portal-frontend](https://github.com/M-SanaUllah0764/job-portal-frontend).

## Tech stack

- Node.js and Express 4
- MongoDB with Mongoose 8
- JWT authentication (`jsonwebtoken`) with password hashing (`bcryptjs`)
- CORS and environment-based configuration (`dotenv`)
- PM2 for production process management

## Getting started

Prerequisites: Node.js, npm, and a MongoDB database (local or Atlas).

```bash
git clone https://github.com/M-SanaUllah0764/job-portal-backend.git
cd job-portal-backend
npm install
```

Create a `.env` file with the database connection and JWT secret your deployment uses, then start the server:

```bash
npm start
```

For production with PM2:

```bash
npm run prod
```

## Related repository

- Frontend: [job-portal-frontend](https://github.com/M-SanaUllah0764/job-portal-frontend) — React, Material UI, React Router

## Author

**Muhammad Sanaullah** — Team Lead & Full Stack Engineer
[Portfolio](https://m-sanaullah.netlify.app) · [LinkedIn](https://www.linkedin.com/in/m-sanaullah-eng/) · [GitHub](https://github.com/M-SanaUllah0764)
