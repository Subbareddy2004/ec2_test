# MERN Stack Authentication App

Simple login/signup application with dashboard for AWS deployment learning.

## Setup Instructions

### Backend Setup
```bash
cd backend
npm install
```

Update `backend/.env` with your MongoDB connection string (local or MongoDB Atlas for AWS deployment).

### Frontend Setup
```bash
cd frontend
npm install
```

## Running Locally

### Start MongoDB
Make sure MongoDB is running locally or use MongoDB Atlas.

### Start Backend
```bash
cd backend
npm start
```
Backend runs on http://localhost:5000

### Start Frontend
```bash
cd frontend
npm run dev
```
Frontend runs on http://localhost:5173

## Features
- User signup with name, email, password
- User login with email, password
- JWT authentication
- Protected dashboard route
- Welcome message with user name

## AWS Deployment Notes

### Backend (EC2 or Elastic Beanstalk)
- Use MongoDB Atlas for database
- Set environment variables in AWS
- Update CORS settings for production frontend URL

### Frontend (S3 + CloudFront or Amplify)
- Update API URL in axios calls to production backend URL
- Build with `npm run build`
- Deploy dist folder

### Environment Variables for Production
- `MONGODB_URI`: MongoDB Atlas connection string
- `JWT_SECRET`: Strong secret key
- `PORT`: 5000 or AWS assigned port
