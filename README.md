# Forever - Full Stack E-Commerce (MERN)

> Based on the GreatStack YouTube tutorial: https://youtu.be/7E6um7NGmeE

A fully functional e-commerce website built with the MERN stack — MongoDB, Express, React, Node.js — with Stripe & Razorpay payment integration and a Cloudinary image upload system.

---

## Project Structure

```
forever/
├── backend/        # Node.js + Express API
├── frontend/       # React (Vite) — Customer-facing store
└── admin/          # React (Vite) — Admin dashboard
```

---

## Features

- User registration & login (JWT)
- Admin login & protected routes
- Product listing, filtering, sorting, search
- Product detail page with image gallery & size selection
- Shopping cart (persisted to DB for logged-in users)
- Checkout with 3 payment methods: COD, Stripe, Razorpay
- Order history for users
- Admin panel: Add / Remove products, manage orders & status
- Cloudinary image uploads via Multer
- Fully responsive with Tailwind CSS

---

## Prerequisites

- Node.js v18+
- MongoDB Atlas account (or local MongoDB)
- Cloudinary account
- Stripe account
- Razorpay account

---

## Setup Instructions

### 1. Backend

```bash
cd backend
npm install
```

Create a `.env` file in `/backend` (copy from `.env.example`):

```
MONGODB_URI=your_mongodb_connection_string
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key
JWT_SECRET=your_jwt_secret_random_string
ADMIN_EMAIL=admin@forever.com
ADMIN_PASSWORD=admin123
STRIPE_SECRET_KEY=your_stripe_secret_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
PORT=4000
```

```bash
npm run dev     # starts on http://localhost:4000
```

---

### 2. Frontend

```bash
cd frontend
npm install
```

Create a `.env` file in `/frontend`:

```
VITE_BACKEND_URL=http://localhost:4000
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

```bash
npm run dev     # starts on http://localhost:5173
```

---

### 3. Admin Panel

```bash
cd admin
npm install
```

Create a `.env` file in `/admin`:

```
VITE_BACKEND_URL=http://localhost:4000
```

```bash
npm run dev     # starts on http://localhost:5174
```

---

## Tech Stack

| Layer     | Technology                              |
|-----------|-----------------------------------------|
| Frontend  | React, Vite, Tailwind CSS, Axios        |
| Backend   | Node.js, Express.js                     |
| Database  | MongoDB + Mongoose                      |
| Auth      | JWT (jsonwebtoken) + bcrypt             |
| Payments  | Stripe, Razorpay                        |
| Images    | Cloudinary + Multer                     |
| Toasts    | React Toastify                          |

---

## Important Notes

- The `assets/` folders in `frontend/src/assets/` and `admin/src/assets/` need the actual image files (logo, hero image, icons etc.) from the GreatStack tutorial's source code ZIP.
- You can download the official assets from: https://topmate.io/greatstack/714157

---

## Deployment (Vercel)

1. Push the repo to GitHub
2. On Vercel, deploy `backend`, `frontend`, and `admin` as **three separate projects**
3. Set the appropriate environment variables for each on the Vercel dashboard
4. Update `VITE_BACKEND_URL` in frontend and admin to your deployed backend URL
