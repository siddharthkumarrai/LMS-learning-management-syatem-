# 📚 Skills LMS — Learning Management System

<div align="center">

![Skills LMS Banner](https://img.shields.io/badge/Skills-LMS-blueviolet?style=for-the-badge&logo=bookstack&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-skillslms.vercel.app-green?style=for-the-badge&logo=vercel)](https://skillslms.vercel.app)
[![Backend](https://img.shields.io/badge/Backend-Render-46E3B7?style=for-the-badge&logo=render)](https://render.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

A **full-stack Learning Management System** built with the **MERN stack**, featuring separate dashboards for **Instructors** and **Students**, **Razorpay** payment integration, **Cloudinary** media management, and **JWT-based authentication**.

</div>

---

## 🌐 Live URLs

| Service    | URL                                                                 |
|------------|---------------------------------------------------------------------|
| 🖥 Frontend | [https://skillslms.vercel.app](https://skillslms.vercel.app)       |
| ⚙️ Backend  | Deployed on [Render](https://render.com) (REST API)                 |

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Clone the Repository](#clone-the-repository)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Variables](#-environment-variables)
  - [Backend `.env`](#backend-env)
  - [Frontend `.env`](#frontend-env)
- [Deploying to Render (Backend)](#-deploying-to-render-backend)
- [Deploying to Vercel (Frontend)](#-deploying-to-vercel-frontend)
- [API Endpoints](#-api-endpoints)
- [Razorpay Payment Integration](#-razorpay-payment-integration)
- [Dashboards Overview](#-dashboards-overview)
  - [Student Dashboard](#-student-dashboard)
  - [Instructor Dashboard](#-instructor-dashboard)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

### 🧑‍🎓 Student Features
- Register & login with JWT authentication
- Browse and search all available courses
- Purchase courses via **Razorpay** payment gateway
- Watch video lectures (hosted on **Cloudinary**)
- Track course progress (lecture-by-lecture)
- View enrolled courses on personal dashboard
- Update profile (name, avatar)

### 👨‍🏫 Instructor Features
- Create, edit, and delete courses
- Upload course thumbnail and video lectures to **Cloudinary**
- Manage course content (add/remove/reorder lectures)
- Toggle course publish/unpublish status
- View enrolled students per course
- Revenue and enrollment analytics dashboard

### 🔐 Auth & Security
- JWT-based access tokens stored in HTTP-only cookies
- Password hashing with **bcrypt**
- Protected routes (role-based: student / instructor)
- Middleware-level authentication guard on all private APIs

### 💳 Payments
- Razorpay order creation on backend
- Frontend checkout with Razorpay JS SDK
- Payment verification using Razorpay signature
- Purchase record stored in database post-verification

---

## 🛠 Tech Stack

### Frontend
| Technology        | Purpose                          |
|-------------------|----------------------------------|
| React (Vite)      | UI framework                     |
| TypeScript        | Type safety                      |
| Redux Toolkit     | Global state management          |
| React Router DOM  | Client-side routing              |
| Axios             | HTTP client for API calls        |
| Tailwind CSS      | Utility-first styling            |
| Shadcn/ui         | UI component library             |
| Razorpay JS SDK   | Payment checkout                 |
| React Hot Toast   | Notifications                    |

### Backend
| Technology    | Purpose                            |
|---------------|------------------------------------|
| Node.js       | Runtime                            |
| Express.js    | REST API framework                 |
| MongoDB       | NoSQL database                     |
| Mongoose      | MongoDB ODM                        |
| JWT           | Authentication tokens              |
| Bcrypt        | Password hashing                   |
| Cloudinary    | Video & image storage              |
| Multer        | File upload handling               |
| Razorpay SDK  | Payment processing                 |
| Cookie-parser | Cookie middleware                  |
| CORS          | Cross-origin resource sharing      |
| Dotenv        | Environment variable management    |

### Deployment
| Service   | Used For              |
|-----------|-----------------------|
| Render    | Backend (Node.js API) |
| Vercel    | Frontend (React/Vite) |
| MongoDB Atlas | Cloud database    |
| Cloudinary | Media CDN            |

---

## 📁 Project Structure

```
LMS/
├── backend/                    # Express.js REST API
│   ├── controllers/            # Route handler logic
│   │   ├── user.controller.js
│   │   ├── course.controller.js
│   │   ├── lecture.controller.js
│   │   └── payment.controller.js
│   ├── models/                 # Mongoose schemas
│   │   ├── user.model.js
│   │   ├── course.model.js
│   │   ├── lecture.model.js
│   │   └── coursePurchase.model.js
│   ├── routes/                 # Express route definitions
│   │   ├── user.route.js
│   │   ├── course.route.js
│   │   ├── lecture.route.js
│   │   └── payment.route.js
│   ├── middlewares/            # Auth & file upload middleware
│   │   ├── isAuthenticated.js
│   │   └── multer.js
│   ├── utils/                  # Helper utilities
│   │   ├── cloudinary.js
│   │   ├── generateToken.js
│   │   └── db.js
│   ├── .env                    # Environment variables (not committed)
│   ├── index.js                # App entry point
│   └── package.json
│
├── frontend/                   # React + Vite app
│   ├── src/
│   │   ├── app/                # Redux store setup
│   │   │   └── store.ts
│   │   ├── components/         # Reusable UI components
│   │   │   ├── Navbar.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── CourseCard.tsx
│   │   │   └── ...
│   │   ├── features/           # Redux slices (RTK Query)
│   │   │   ├── authSlice.ts
│   │   │   ├── api/
│   │   │   │   ├── authApi.ts
│   │   │   │   ├── courseApi.ts
│   │   │   │   └── purchaseApi.ts
│   │   ├── pages/              # Page-level components
│   │   │   ├── Login.tsx
│   │   │   ├── Register.tsx
│   │   │   ├── HeroPage.tsx
│   │   │   ├── CourseDetail.tsx
│   │   │   ├── CourseProgress.tsx
│   │   │   ├── student/
│   │   │   │   └── MyLearning.tsx
│   │   │   └── instructor/
│   │   │       ├── Dashboard.tsx
│   │   │       ├── CourseTable.tsx
│   │   │       ├── AddCourse.tsx
│   │   │       ├── EditCourse.tsx
│   │   │       └── AddLecture.tsx
│   │   ├── App.tsx             # Route definitions
│   │   └── main.tsx            # Entry point
│   ├── .env                    # Frontend env variables
│   ├── index.html
│   ├── tailwind.config.ts
│   ├── vite.config.ts
│   └── package.json
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- **Node.js** v18+ — [Download](https://nodejs.org)
- **npm** or **yarn**
- **MongoDB** (local) or a **MongoDB Atlas** cluster
- **Git**

### Clone the Repository

```bash
git clone https://github.com/siddharthkumarrai/LMS.git
cd LMS
```

---

### Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory (see [Environment Variables](#-environment-variables) below).

```bash
# Start the backend development server
npm run dev

# OR start in production mode
npm start
```

The backend will start at: `http://localhost:8080` (or whichever PORT you set).

---

### Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend/` directory (see below).

```bash
# Start the frontend dev server
npm run dev
```

The frontend will start at: `http://localhost:5173`

---

## 🔑 Environment Variables

### Backend `.env`

Create `backend/.env` with the following:

```env
# ── Server ──────────────────────────────────────────
PORT=8080
NODE_ENV=development

# ── MongoDB ─────────────────────────────────────────
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/lms

# ── JWT ─────────────────────────────────────────────
SECRET_KEY=your_super_secret_jwt_key_here

# ── Cloudinary ──────────────────────────────────────
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# ── Razorpay ────────────────────────────────────────
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

# ── CORS ────────────────────────────────────────────
FRONTEND_URL=http://localhost:5173
```

> ⚠️ **Never commit your `.env` file.** It is already listed in `.gitignore`.

---

### Frontend `.env`

Create `frontend/.env` with the following:

```env
VITE_API_URL=http://localhost:8080/api/v1
VITE_RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
```

For production (after deploying backend to Render):

```env
VITE_API_URL=https://your-render-app.onrender.com/api/v1
VITE_RAZORPAY_KEY_ID=rzp_live_xxxxxxxxxxxx
```

---

## ☁️ Deploying to Render (Backend)

Follow these steps to deploy the backend on [Render](https://render.com):

1. **Push** your code to GitHub (or it's already pushed).

2. Go to [https://dashboard.render.com](https://dashboard.render.com) → **New** → **Web Service**.

3. Connect your **GitHub repo** and select the `LMS` repository.

4. Set the following in Render's dashboard:

   | Setting           | Value                   |
   |-------------------|-------------------------|
   | **Root Directory**| `backend`               |
   | **Environment**   | `Node`                  |
   | **Build Command** | `npm install`           |
   | **Start Command** | `node index.js`         |

5. Under **Environment Variables**, add all the keys from your `backend/.env` file.

6. Click **Deploy**. Render will build and start your server.

7. Copy the generated Render URL (e.g., `https://lms-api.onrender.com`) and update your frontend `.env`:

   ```env
   VITE_API_URL=https://lms-api.onrender.com/api/v1
   ```

> 💡 **Render Free Tier Note:** Free-tier services on Render spin down after 15 minutes of inactivity. The first request after idle may take ~30 seconds to respond. Consider upgrading to a paid plan for production.

---

## 🌍 Deploying to Vercel (Frontend)

1. Go to [https://vercel.com/new](https://vercel.com/new) and import your GitHub repository.

2. Set the **Root Directory** to `frontend`.

3. Add environment variables in Vercel's dashboard:
   - `VITE_API_URL` → your Render backend URL
   - `VITE_RAZORPAY_KEY_ID` → your Razorpay key

4. Click **Deploy**. Vercel auto-detects Vite and handles the build.

5. Your app will be live at `https://your-project.vercel.app`.

---

## 📡 API Endpoints

### Auth Routes — `/api/v1/user`

| Method | Endpoint              | Description                  | Auth Required |
|--------|-----------------------|------------------------------|---------------|
| POST   | `/register`           | Register new user            | ❌            |
| POST   | `/login`              | Login & receive JWT cookie   | ❌            |
| GET    | `/logout`             | Clear auth cookie            | ✅            |
| GET    | `/profile`            | Get logged-in user profile   | ✅            |
| PUT    | `/profile/update`     | Update name & avatar         | ✅            |

### Course Routes — `/api/v1/course`

| Method | Endpoint                    | Description                      | Auth Required |
|--------|-----------------------------|----------------------------------|---------------|
| GET    | `/`                         | Get all published courses        | ❌            |
| GET    | `/search`                   | Search courses by query          | ❌            |
| GET    | `/:courseId`                | Get single course details        | ❌            |
| POST   | `/`                         | Create course (instructor only)  | ✅ Instructor |
| PUT    | `/:courseId`                | Update course                    | ✅ Instructor |
| DELETE | `/:courseId`                | Delete course                    | ✅ Instructor |
| PATCH  | `/:courseId`                | Toggle publish status            | ✅ Instructor |
| GET    | `/instructor/courses`       | Get instructor's own courses     | ✅ Instructor |

### Lecture Routes — `/api/v1/course/:courseId/lecture`

| Method | Endpoint            | Description                   | Auth Required |
|--------|---------------------|-------------------------------|---------------|
| POST   | `/`                 | Add lecture to course         | ✅ Instructor |
| GET    | `/`                 | Get all lectures for course   | ✅            |
| PUT    | `/:lectureId`       | Update lecture details        | ✅ Instructor |
| DELETE | `/:lectureId`       | Remove lecture                | ✅ Instructor |

### Payment Routes — `/api/v1/purchase`

| Method | Endpoint                         | Description                          | Auth Required |
|--------|----------------------------------|--------------------------------------|---------------|
| POST   | `/checkout/create-order`         | Create Razorpay order                | ✅            |
| POST   | `/checkout/verify`               | Verify payment & unlock course       | ✅            |
| GET    | `/course/:courseId/detail-with-status` | Check if course is purchased   | ✅            |
| GET    | `/`                              | Get all purchased courses (student)  | ✅            |

### Progress Routes — `/api/v1/progress`

| Method | Endpoint                       | Description                          | Auth Required |
|--------|--------------------------------|--------------------------------------|---------------|
| GET    | `/:courseId`                   | Get course progress for user         | ✅            |
| POST   | `/:courseId/lecture/:lectureId/view` | Mark lecture as viewed         | ✅            |
| POST   | `/:courseId/complete`          | Mark entire course as complete       | ✅            |
| POST   | `/:courseId/incomplete`        | Mark course as incomplete            | ✅            |

---

## 💳 Razorpay Payment Integration

This LMS uses **Razorpay** to handle course purchases. Here's how the payment flow works:

```
Student clicks "Buy Course"
         │
         ▼
Frontend calls POST /api/v1/purchase/checkout/create-order
         │
         ▼
Backend creates a Razorpay Order (with amount, currency, receipt)
         │
         ▼
Frontend opens Razorpay Checkout popup (using Razorpay JS SDK)
         │
         ▼
Student completes payment
         │
         ▼
Frontend calls POST /api/v1/purchase/checkout/verify
  (sends razorpay_order_id, razorpay_payment_id, razorpay_signature)
         │
         ▼
Backend verifies HMAC-SHA256 signature
         │
         ▼
On success: CoursePurchase record created → Course unlocked for student
```

### Setup Razorpay

1. Sign up at [https://razorpay.com](https://razorpay.com)
2. Go to **Settings → API Keys** → Generate key for **Test Mode**
3. Copy `Key ID` and `Key Secret` into your `.env` files
4. For production, switch to **Live Mode** keys

---

## 🖥 Dashboards Overview

### 🧑‍🎓 Student Dashboard

Accessible at `/my-learning` after login.

- View all **enrolled/purchased** courses
- Continue watching from last position
- See overall progress per course (% completed)
- Access profile settings

### 👨‍🏫 Instructor Dashboard

Accessible at `/instructor/dashboard` for users with `role: instructor`.

- **Overview Panel** — Total published courses, total enrolled students, estimated revenue
- **Course Table** — List all your courses with status (published/draft), enrolled count, and quick actions
- **Create Course** — Add title, category, price, description, and thumbnail
- **Edit Course** — Update course info and manage lectures
- **Add Lecture** — Upload video (to Cloudinary), set title, set free-preview toggle

---

## 🖼 Screenshots

> _(Add your own screenshots here by uploading images to the `assets/` folder and referencing them below.)_

```markdown
![Home Page](./assets/homepage.png)
![Student Dashboard](./assets/student-dashboard.png)
![Instructor Dashboard](./assets/instructor-dashboard.png)
![Course Player](./assets/course-player.png)
![Razorpay Checkout](./assets/razorpay-checkout.png)
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** this repository
2. Create your feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "feat: add my feature"`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a **Pull Request**

Please make sure your code follows the existing code style and is properly tested.

---

## 🐛 Known Issues / TODOs

- [ ] Email notifications on purchase (Nodemailer integration)
- [ ] Course rating & review system
- [ ] Coupon/discount code support
- [ ] Admin panel for platform-level management
- [ ] Mobile app (React Native)
- [ ] Render free-tier cold start mitigation (ping service)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Siddharth Kumar Rai**

[![GitHub](https://img.shields.io/badge/GitHub-siddharthkumarrai-181717?style=flat&logo=github)](https://github.com/siddharthkumarrai)

---

<div align="center">
  <sub>Built with ❤️ using the MERN Stack</sub>
</div>
