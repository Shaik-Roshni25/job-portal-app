Job Portal Web Application (MERN Stack)

Developed by Roshni

A full-stack Job Portal application built using the MERN stack (MongoDB, Express.js, React.js, Node.js). Users can browse and apply for jobs, while employers can post job listings and manage applications. This is a customized version showcasing my full-stack development skills.

Features

User Authentication: Secure login/signup using JWT for both job seekers and employers

Job Listings: Browse, search, and filter jobs

Application Management: Track applications as a job seeker; manage applicants as an employer

Responsive Design: Works on desktop and mobile

Image Upload: Employers can upload company logos using Cloudinary

Deployment: Frontend hosted on Vercel, backend hosted on Render

Technologies Used

Frontend: React.js, React Router, Bootstrap

Backend: Node.js, Express.js

Database: MongoDB Atlas

Authentication: JWT, Bcrypt

Image Upload: Cloudinary

Deployment: Vercel (frontend), Render (backend)

My Contributions / Customizations

Set up and ran the project locally

Improved UI/UX with Bootstrap and responsive tweaks

Configured full CRUD operations for jobs and applications

Deployed frontend on Vercel and backend on Render

Gained hands-on experience with MERN stack, JWT authentication, and cloud deployment

Getting Started
Prerequisites

Node.js v22.2.0 or above

MongoDB Atlas account (or local MongoDB)

Cloudinary account

Installation

Clone the repo:

git clone https://github.com/<YourUsername>/job-portal-app.git
cd job-portal-app


Install backend dependencies:

cd backend
npm install


Install frontend dependencies:

cd ../frontend
npm install


Set up environment variables in backend/config/config.env:

PORT=4000
FRONTEND_URL=http://localhost:5173
DB_URL=<your MongoDB connection string>
JWT_SECRET_KEY=<your secret key>
JWT_EXPIRE=7d
COOKIE_EXPIRE=7
CLOUDINARY_CLOUD_NAME=<Cloudinary cloud name>
CLOUDINARY_API_KEY=<Cloudinary API key>
CLOUDINARY_API_SECRET=<Cloudinary API secret>


Start backend server:

cd ../backend
node server.js


Start frontend server:

cd ../frontend
npm run dev


Open browser at http://localhost:5173

Contact

Roshni
GitHub: https://github.com/<YourUsername>

Original Project Credit: Abhishek Rajput