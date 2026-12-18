# Prescripto: Doctor Appointment App

A full stack doctor appointment booking app built with the MERN stack. Patients find a doctor by speciality, book a slot and pay online. Doctors manage their own appointments, and an admin manages doctors and bookings.

## Features

**Patient app (`frontend`)**
- Browse doctors and filter them by speciality
- Book an appointment slot and see your upcoming appointments
- Cancel an appointment or pay for it online with Razorpay
- Sign up, log in and edit your profile with a photo

**Admin and doctor panel (`admin`)**
- Admin: dashboard, add a doctor with a photo, list doctors, turn availability on or off, see and cancel appointments
- Doctor: dashboard with earnings and bookings, mark appointments complete or cancelled, edit profile

**Backend (`backend`)**
- REST API with separate routes for users, doctors and admin, protected with JWT
- Password hashing with bcrypt
- Image uploads with Multer and Cloudinary
- Razorpay order creation and payment verification

## Tech stack

| Part | Built with |
| --- | --- |
| Frontend and admin | React, Vite, Tailwind CSS, React Router, Axios, React Toastify |
| Backend | Node.js, Express, MongoDB, Mongoose, JWT, bcrypt, Multer, Cloudinary, Razorpay |

## Project structure

```
Prescripto-Doctor-Appointment-App/
├── frontend/   # patient app
├── admin/      # admin and doctor panel
└── backend/    # Express API
```

## Running it locally

```bash
cd backend && npm install && npm run server   # port 4000 by default
cd frontend && npm install && npm run dev
cd admin && npm install && npm run dev
```

Create `backend/.env` with:

```
PORT=4000
MONGODB_URI=
JWT_SECRET=
ADMIN_EMAIL=
ADMIN_PASSWORD=
CLOUDINARY_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_SECRET_KEY=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
CURRENCY=INR
```

Create `frontend/.env` and `admin/.env` with:

```
VITE_BACKEND_URL=http://localhost:4000
VITE_RAZORPAY_KEY_ID=
```
