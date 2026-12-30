# SkillSphere

SkillSphere is a full-stack freelance marketplace and collaboration platform that connects **Clients**, **Freelancers**, and **Admins**. It supports end-to-end project workflows—from posting gigs, submitting proposals, and booking availability slots to tracking milestones, processing Razorpay payments, chatting in real time, and holding peer-to-peer WebRTC video calls.

---

## Key Features

### Authentication & Security
- **Email/Password Registration & Login** with JWT authentication and `bcrypt` password hashing
- **Google OAuth** sign-in (`@react-oauth/google` + `google-auth-library`)
- **Email Verification** & **Forgot / Reset Password** flows
- **Two-Factor Authentication (2FA)** using TOTP (`speakeasy` & `qrcode`)

### Client Features
- **Post & Manage Gigs** with file attachments (Cloudinary) and milestone breakdowns
- **Browse & Search Freelancers** with profile views and review analytics
- **Invite Freelancers** directly to gigs and review incoming proposals
- **Book Availability Slots** on freelancer schedules
- **Track Gig Progress** via milestone statuses, deadlines, and freelancer progress logs
- **Milestone Payments** powered by Razorpay (create order, verify payment, release milestone funds, or request refunds)

### Freelancer Features
- **Freelancer Profile & Verification Badge** with resume and ID document uploads for admin review
- **Gig Marketplace** with search, gig details, proposal submission, and invitation management
- **Work Tracker** for updating milestone statuses and posting progress logs
- **Schedule Management** to publish, view, and cancel bookable availability slots
- **Dashboard Analytics** and transaction history

### Real-Time Communication & Notifications
- **Real-Time Chat** powered by Socket.IO with typing indicators, read receipts, online user presence, and file attachments
- **1-on-1 Video Calls** using WebRTC signaling over Socket.IO (`call:initiate`, `call:answer`, `call:reject`, `call:ice-candidate`, `call:end`) with audio/video mute toggles
- **In-App & Email Notifications** (`nodemailer` / `resend`)
- **Automated Milestone Reminders** via `node-cron` (7-day, 3-day, and 1-day deadline reminders)

### Admin Dashboard
- **User Management** (view users, suspend/unsuspend accounts)
- **Freelancer Verification Review** (inspect uploaded documents and approve/reject verification badges)
- **Gig Moderation** (approve or reject pending gigs)
- **Payment Monitoring & Fraud Flags**
- **Platform Analytics Overview**

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS v4, React Router DOM, Axios, Socket.IO Client, Recharts, Lucide React, `@react-oauth/google`, Day.js |
| **Backend** | Node.js (ES Modules), Express 5, MongoDB, Mongoose, Socket.IO, `node-cron` |
| **Auth & Security** | JWT (`jsonwebtoken`), `bcrypt`, `google-auth-library`, `speakeasy`, `qrcode` |
| **Payments & Media** | Razorpay, Cloudinary, Multer, `multer-storage-cloudinary` |
| **Email** | Nodemailer, Resend |

---

## Project Structure

```text
SkillSphere/
├── backend/
│   ├── package.json
│   └── src/
│       ├── app.js                  # Express app, CORS, webhook & API routes
│       ├── index.js                # HTTP server, MongoDB connection, Socket.IO & cron init
│       ├── config/                 # Database, Cloudinary, Mail, and Razorpay configs
│       ├── controller/             # Route controllers (auth, gigs, proposals, payments, chat, admin, etc.)
│       ├── middleware/             # Auth, role-based access control, Multer upload middleware
│       ├── models/                 # Mongoose schemas (User, Profile, Gig, Proposal, Payment, Chat, Review, Notification)
│       ├── routes/                 # Express routers mounted under /api/v1
│       ├── services/               # Email and notification services
│       └── utils/                  # Socket.IO handlers, milestone reminder cron, analytics & profile helpers
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── hooks/
    │   └── useVideoCall.js         # WebRTC peer connection & call state hook
    └── src/
        ├── App.jsx                 # Client-side routing & role-protected routes
        ├── main.jsx                # App entry point with Router, GoogleOAuthProvider & NotificationProvider
        ├── components/             # Reusable UI, dashboard widgets, notifications, payments, video call modal
        ├── context/                # NotificationContext
        ├── data/                   # Dashboard and sidebar configuration
        ├── pages/                  # Auth, Client, Freelancer, Admin, Chat, Marketplace & Profile pages
        └── services/               # Axios API client (api.js) & Socket.IO client (socket.js)
```

---

## Getting Started

### Prerequisites
- **Node.js** (v18+ recommended)
- **MongoDB** (local instance or MongoDB Atlas)
- Accounts/keys for **Cloudinary**, **Razorpay**, **Google OAuth**, and **SMTP / Email**

### 1. Clone the Repository

```bash
git clone https://github.com/AditiV-19/SkillSphere.git
cd SkillSphere
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory:

```env
PORT=4000
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d

CLIENT_URL=http://localhost:5173
FRONTEND_URL=http://localhost:5173

GOOGLE_CLIENT_ID=your_google_client_id

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
RAZORPAY_WEBHOOK_SECRET=your_razorpay_webhook_secret

EMAIL=your_sender_email
EMAIL_USER=your_smtp_user
EMAIL_PASSWORD=your_smtp_password
```

> **Note:** The frontend API client (`frontend/src/services/api.js`) and Socket.IO client (`frontend/src/services/socket.js`) connect to `http://localhost:4000` by default, so set `PORT=4000` in `backend/.env` for local development.

Start the backend development server:

```bash
npm run dev
```

### 3. Frontend Setup

Open a new terminal in the project root:

```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend/` directory:

```env
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

Start the frontend development server:

```bash
npm run dev
```

The frontend will be available at `http://localhost:5173`.

---

## API Overview

All REST endpoints are mounted under `/api/v1` in `backend/src/app.js` (with the Razorpay webhook handler mounted at `POST /`):

| Prefix | Description |
| :--- | :--- |
| `/api/v1` | User registration, login, Google OAuth, email verification, password reset, and 2FA |
| `/api/v1/profile/freelancer` | Freelancer profile CRUD, search, verification requests, and dashboard analytics |
| `/api/v1/profile/client` | Client profile CRUD and browsing freelancers |
| `/api/v1/users/upload` | Image, resume, project file, chat file, and verification document uploads |
| `/api/v1/client/gig` | Gig CRUD, search, invitations, proposals, active/assigned gigs, milestones, and progress logs |
| `/api/v1/reviews` | Submit reviews, fetch user reviews, gig review status, and review analytics |
| `/api/v1/chat` | Conversations, messages, and read status |
| `/api/v1/notifications` | Fetch, mark read, and delete notifications |
| `/api/v1/payments` | Razorpay order creation, payment verification, milestone release, refunds, and transactions |
| `/api/v1/availability` | Freelancer availability slot management and client slot booking/cancellation |
| `/api/v1/admin` | User management, gig approvals, payment/fraud monitoring, and platform analytics |

---

## License

This project is licensed under the **ISC** License.
