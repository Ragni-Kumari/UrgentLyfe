# ⚡ UrgentLyfe – AI-Powered Home Services Platform

## 🚀 Introduction

UrgentLyfe is an AI-powered home services platform that connects customers with service providers for easy booking, emergency assistance, and smart service management. It integrates Google Gemini AI to provide intelligent assistance and improve the overall home service experience.

## ✨ Key Features

- 🔐 User Registration, Login & Authentication
- 🛠️ Home Service Discovery & Booking
- 🚨 Emergency SOS Services
- 🤖 Gemini AI Chat Assistant
- 🩺 AI-Powered Service Diagnosis
- 💰 Smart Service Price Estimation
- 👨‍🔧 Service Provider Dashboard
- 📊 Admin Dashboard & Analytics
- 📍 Location-Based Services & Navigation
- 🚗 Booking Tracking & Management
- 🎁 Referral & Rewards System
- ⭐ Customer Reviews & Ratings
- 🧾 Invoice Generation
- 📱 Responsive User Interface

## 🛠️ Technology Stack

**Frontend:**
- React.js
- TypeScript
- Vite
- Tailwind CSS

**Backend:**
- Node.js
- Express.js
- TypeScript

**AI Integration:**
- Google Gemini API

**Libraries & Tools:**
- JWT Authentication
- bcryptjs
- Lucide React
- Recharts
- Motion
- esbuild

## 📂 Project Structure

```text
UrgentLyfe/
│
├── backend/
│   ├── config/
│   ├── data/
│   ├── middleware/
│   ├── routes/
│   └── app.ts
│
├── frontend/
│   └── src/
│       ├── api/
│       ├── components/
│       ├── data/
│       ├── hooks/
│       └── App.tsx
│
├── ml_models/
│   ├── pricing/
│   ├── matching/
│   ├── anomaly_detector/
│   ├── nlp/
│   └── sentiment/
│
├── server.ts
├── package.json
├── vite.config.ts
└── .env.example
```

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd UrgentLyfe1-main
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory.

```env
GEMINI_API_KEY=your_gemini_api_key
JWT_SECRET=your_private_secret_key
APP_URL=http://localhost:3000
PORT=3000
```

Get your Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

### 4. Run Development Server

```bash
npm run dev
```

Open your browser:

```text
http://localhost:3000
```

### 5. Production Build

```bash
npm run build
```

Start the production server:

```bash
npm start
```

## 🌐 Live Demo

**Live Website:** https://urgentlyfe-h6pt.onrender.com

## 🔌 Backend API Routes

| API Route | Description |
|---|---|
| `/api/auth` | User authentication |
| `/api/users` | User management |
| `/api/bookings` | Booking management |
| `/api/providers` | Service provider management |
| `/api/admin` | Admin operations |
| `/api/referrals` | Referral management |
| `/api` | Services, AI and analytics |

## 🗄️ Database

The current implementation uses an in-memory database with predefined sample data. Data may be lost when the server restarts.

## 🎯 Project Objective

The main objective of UrgentLyfe is to simplify home service booking by providing a centralized platform where customers can easily find professionals, book services, access emergency assistance, and receive AI-powered support.

## 🔮 Future Enhancements

- Integration with a persistent MongoDB database.
- Secure online payment gateway.
- Advanced real-time technician tracking.
- Enhanced AI-based service recommendations.

---

<div align="center">

### ⚡ UrgentLyfe

**Smart Home Services. Simplified with AI.**

Developed with ❤️ by Team UrgentLyfe.

</div>
