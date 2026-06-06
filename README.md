# AI Interview Preparation Platform

An AI-powered interview preparation and resume analysis platform that helps users evaluate their resumes, identify skill gaps, generate interview questions, and create personalized preparation plans.

## Features

* User Authentication and Authorization using JWT
* Secure Password Hashing with bcrypt
* Resume Upload and PDF Processing
* AI-Powered Resume Analysis
* Personalized Interview Question Generation
* Skill Gap Identification
* Custom Preparation Roadmaps
* Protected Routes and Session Management
* MongoDB Database Integration

## Tech Stack

### Frontend

* React.js
* React Router
* Axios
* Sass
* Vite

### Backend

* Node.js
* Express.js
* JWT Authentication
* bcrypt

### Database

* MongoDB
* Mongoose

### AI Integration

* Google Generative AI (Gemini)

## Project Structure

frontend/
├── src/
├── public/
└── package.json

backend/
├── src/
│ ├── controllers/
│ ├── routes/
│ ├── models/
│ ├── middlewares/
│ ├── services/
│ └── config/
├── server.js
└── package.json

## Installation

### Clone Repository

git clone https://github.com/ashishb24cs1024/interview-ai.git

### Backend Setup

cd backend

npm install

Create a .env file and add:

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

GOOGLE_API_KEY=your_google_api_key

Run Backend:

npm run dev

### Frontend Setup

cd frontend

npm install

npm run dev

## Future Enhancements

* Mock Interview Simulation
* Interview Performance Analytics
* Resume Scoring Dashboard
* Company-Specific Interview Preparation
* AI Chat Assistant

## Author

Ashish Dasari

Computer Science and Engineering, IIT Jodhpur
