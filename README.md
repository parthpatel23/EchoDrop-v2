# 🚀 EchoDrop v2 – Scheduled Messaging Platform

EchoDrop is a **full-stack web application** for scheduling messages and reminders that are sent automatically at the right time over **Email, SMS, WhatsApp and Telegram**.
It is built with an **Angular frontend** and a **Node.js + Express + MongoDB backend**, and it is deployed with **Firebase Hosting** (frontend) and **Render** (backend).

🌐 **Live demo:** [echodrop-c4a0d.web.app](https://echodrop-c4a0d.web.app)
<sub>The backend runs on Render's free tier, so the first request after a while can take a little longer while it wakes up.</sub>

> This is the second version of [EchoDrop](https://github.com/parthpatel23/EchoDrop), rebuilt with a new UI, Telegram reminders, message templates, an admin console and deployment.

---

## 🧠 Problem Statement

People often need to send reminders, wishes or important messages at a **specific future time** without having to remember to do it manually.
EchoDrop lets you write the message once, pick the channel and time, and the backend delivers it automatically.

---

## 🆕 What's New in v2

- 💬 **Telegram reminders** as a new channel
- 📝 **Message templates** (Birthday Wish, Meeting Reminder, Follow-up, Drink Water, Study, Exercise)
- 🔁 **Reschedule** and **Again** (schedule a past message again) actions
- 🛡 **Admin / Owner console** with usage stats, user management and recent failed messages
- ⚙️ **Account settings** with profile and a default channel for new messages
- ❓ **Help assistant** that answers common questions inside the app
- 🔔 Toast notifications, a refreshed UI, and Privacy Policy / Terms / Contact pages
- 🚦 **Rate limiting** on the API
- ☁️ **Deployed** on Firebase Hosting + Render

---

## ✨ Features

- 🔐 **Authentication**
  - Email/password sign-up and login with **JWT** (passwords hashed with bcrypt)
  - **Continue with Google** sign-in via Passport.js
  - Route guards in Angular and auth middleware on the API

- ⏰ **Scheduling**
  - Two modes: **Send to others** (Email, SMS, WhatsApp) and **Personal reminder** (Telegram)
  - Optional templates to pre-fill the message
  - Pick any future date and time; the scheduler checks for due messages every minute

- 📋 **My Messages**
  - Filter by status: Pending, Processing, Sent, Failed, Cancelled
  - **Edit**, **Reschedule** or **Cancel** pending messages
  - **Again** to schedule a sent message again, and **Logs** to see every delivery attempt

- 📩 **Multi-channel delivery**
  - **Email** through the Gmail API (OAuth2) from the user's linked Google account
  - **SMS** and **WhatsApp** through Twilio
  - **Telegram** through the Telegram Bot API

- 🛡 **Admin console** (admins only)
  - Totals for users and messages, broken down by status
  - User list, with the owner able to grant or remove admin access
  - Recent failed messages for troubleshooting

- 🔒 **Security**
  - Secrets kept in `.env` (never committed)
  - `express-rate-limit`: 30 requests / 15 min on auth routes, 100 / 15 min on the API

---

## ⏱ Scheduling Logic

A `node-cron` job in `backend/scheduler.js` runs **every minute** and:

1. Finds `pending` messages whose scheduled time has passed.
2. Marks each one `processing` and counts the attempt.
3. Calls the unified `sendMessage` service (`backend/src/services/sendMessage.js`), which picks the channel:
   - **email** → Gmail API with the sender's OAuth2 refresh token
   - **sms** → Twilio SMS
   - **whatsapp** → Twilio WhatsApp
   - **telegram** → Telegram Bot API
4. Marks the message `sent` or `failed`, adds an entry to its logs, and writes a `MessageLog` record.

---

## 🛠 Tech Stack

### Frontend

* Angular 20 (standalone components)
* TypeScript
* SCSS, Bootstrap 5
* Angular CDK

### Backend

* Node.js
* Express 5
* MongoDB + Mongoose
* JWT, bcrypt, Passport.js (Google OAuth)
* node-cron, express-rate-limit

### APIs & Services

* **Gmail API (OAuth2)** – email delivery
* **Twilio** – SMS & WhatsApp
* **Telegram Bot API** – personal reminders
* **Firebase Hosting** – frontend
* **Render** – backend

---

## 📁 Project Structure

```text
EchoDrop-v2/
├── backend/                          # Node.js + Express API
│   ├── src/
│   │   ├── config/
│   │   │   └── passport.js           # Google OAuth strategy
│   │   ├── middleware/
│   │   │   └── auth.js               # JWT auth middleware
│   │   ├── models/
│   │   │   ├── User.js               # Roles (admin/owner) + default channel
│   │   │   ├── ScheduledMessage.js
│   │   │   └── MessageLog.js
│   │   ├── routes/
│   │   │   ├── auth.js               # Sign-up, login, Google, profile
│   │   │   ├── messages.js           # Create, list, update, cancel, logs
│   │   │   └── admin.js              # Stats, users, admin access, messages
│   │   ├── services/
│   │   │   └── sendMessage.js        # Email / SMS / WhatsApp / Telegram
│   │   └── index.js                  # App entry point + rate limiting
│   ├── scheduler.js                  # Runs every minute (node-cron)
│   ├── generate-token.js             # Helper for Google refresh tokens
│   ├── .env.example
│   └── package.json
│
├── frontend-angular/                 # Angular app
│   ├── src/
│   │   ├── app/
│   │   │   ├── auth/                 # Login & sign-up
│   │   │   ├── dashboard/
│   │   │   ├── messages/
│   │   │   │   ├── schedule-message/
│   │   │   │   └── messages-list/
│   │   │   ├── account-settings/
│   │   │   ├── admin/admin-dashboard/
│   │   │   ├── help-assistant/
│   │   │   ├── pages/                # Privacy, Terms, Contact
│   │   │   ├── shared/               # Toast notifications
│   │   │   ├── navbar/
│   │   │   ├── guards/               # Auth + admin guards
│   │   │   ├── services/
│   │   │   ├── auth.interceptor.ts   # Adds the JWT to API requests
│   │   │   └── app.routes.ts
│   │   ├── environments/             # Local and production API URLs
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── styles.scss
│   ├── firebase.json                 # Firebase Hosting config
│   ├── angular.json
│   └── package.json
│
├── LICENSE
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/parthpatel23/EchoDrop-v2.git
cd EchoDrop-v2
```

### 2️⃣ Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (you can copy `backend/.env.example`):

```env
PORT=5000
MONGO_URI=your_mongodb_url
JWT_SECRET=your_secret_key

# URLs used for OAuth redirects
BASE_URL=http://localhost:5000
FRONTEND_URL=http://localhost:4200

# Google OAuth2 (Google sign-in + Gmail sending)
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REDIRECT_URI=your_redirect_url
GOOGLE_REFRESH_TOKEN=optional_global_refresh_token

# Twilio (SMS & WhatsApp)
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_SMS_PHONE=your_twilio_sms_number
TWILIO_WHATSAPP_PHONE=your_twilio_whatsapp_number

# Telegram (personal reminders)
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_ADMIN_CHAT_ID=your_chat_id
```

Run the backend:

```bash
npm start
```

The API runs at `http://localhost:5000`.

### 3️⃣ Frontend Setup

⚠️ Make sure the backend is running first.

```bash
cd frontend-angular
npm install
ng serve
```

Open in your browser:

```text
http://localhost:4200
```

The frontend reads the API address from `src/environments/environment.ts` (local) and `environment.prod.ts` (production).

---

## 🖼 Screenshots

> Captured from a local run with demo data.

### Login Page
<img width="1600" alt="Login page" src="screenshots/login.png" />

### Dashboard
<img width="1600" alt="Dashboard" src="screenshots/dashboard.png" />

### Schedule Message
<img width="1600" alt="Schedule a message" src="screenshots/schedule.png" />

### My Messages
<img width="1600" alt="Scheduled messages list" src="screenshots/messages.png" />

---

## 📌 Current Limitations

- **Twilio trial / sandbox:** SMS only reaches numbers verified in the Twilio console, and WhatsApp only reaches numbers that joined the sandbox.
- **Telegram:** reminders go to the single chat set in `TELEGRAM_ADMIN_CHAT_ID`, so they work as personal reminders.
- **Gmail:** each user must link their Google account before EchoDrop can send email for them.

---

## 📚 What I Learned

* Building JWT authentication alongside Google OAuth with Passport.js
* Integrating several third-party APIs (Gmail, Twilio, Telegram) behind one service
* Running background jobs with `node-cron` and tracking status and logs per message
* Role-based access (user, admin, owner) on both the API and the Angular routes
* Protecting an API with rate limiting
* Deploying an Angular app to Firebase Hosting and an Express API to Render

---

## 🚀 Future Improvements

* 🔔 Push notifications
* 📊 Delivery analytics charts
* 👥 Telegram reminders to any user's own chat
* 🧪 Unit & integration tests

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a Pull Request

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Parth Patel**
* 🎓 Bachelor of Computer Applications (BCA)
* 🔗 GitHub: [https://github.com/parthpatel23](https://github.com/parthpatel23)
* 🌐 Portfolio: [parthpatel23.github.io](https://parthpatel23.github.io)
