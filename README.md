# Node.js Courses Project

A REST API for a courses platform, built with Node.js, Express 5 and MongoDB (Mongoose).

**Live API:** https://node-js-courses-project.vercel.app

## Stack

- Node.js (ES modules), Express 5
- MongoDB with Mongoose
- JWT for auth, bcrypt for password hashing
- express-validator for request validation
- multer for file uploads

## Configuration

The deployment reads its database connection from the `MONGO_URL` environment variable. For local development, create a `.env` file in the project root:

```
MONGO_URL=mongodb+srv://<user>:<password>@<cluster>/<database>
JWT_SECRET=<a long random string>
PORT=3000
```

## Run it locally

```bash
npm install
npm start
```
