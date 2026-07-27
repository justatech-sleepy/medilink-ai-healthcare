# 🏥 MediLink – Next-Gen Smart Healthcare SaaS & AI Assistant Platform

[![GitHub Repository](https://img.shields.io/badge/GitHub-justatech--sleepy%2Fmedilink--ai--healthcare-181717?style=for-the-badge&logo=github)](https://github.com/justatech-sleepy/medilink-ai-healthcare)
[![Live App URL](https://img.shields.io/badge/Live%20App-MediLink%20Web-007ACC?style=for-the-badge&logo=vercel)](https://medilink-frontend-puce.vercel.app/)
[![Backend API Status](https://img.shields.io/badge/Backend%20API-Render%20Live-46E3B7?style=for-the-badge&logo=render)](https://medilink-backend-tb14.onrender.com)
[![AI Powered](https://img.shields.io/badge/AI%20Model-Gemini%202.5%20Flash-4285F4?style=for-the-badge&logo=google)](https://ai.google.dev/)
[![React 19](https://img.shields.io/badge/Frontend-React%2019-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![Express 5](https://img.shields.io/badge/Backend-Express%205-000000?style=for-the-badge&logo=express)](https://expressjs.com/)
[![License MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **Final Project Submission** — *Ship Your AI App*  
> **Public Repository:** [https://github.com/justatech-sleepy/medilink-ai-healthcare](https://github.com/justatech-sleepy/medilink-ai-healthcare)  
> **Live Deployed App:** [https://medilink-frontend-puce.vercel.app/](https://medilink-frontend-puce.vercel.app/)  
> **Live Backend API:** [https://medilink-backend-tb14.onrender.com](https://medilink-backend-tb14.onrender.com)  

---

## 📌 Executive Summary & Problem Statement

### 🎯 The Real-World Problem
Healthcare providers, private diagnostic clinics, and community medical centers frequently suffer from fragmented operational infrastructure:
1. **Patient Frustration:** Long wait times, manual appointment booking delays, paper-based prescription tracking, and zero instant guidance when seeking routine medical advice off-hours.
2. **Administrative Inefficiencies:** Manual clinical journal logging, uncoordinated doctor rosters, invoice tracking errors, and stock inventory leakage.
3. **Data Integrity & Double-Billing Risks:** Concurrent checkout operations without multi-document ACID transactional integrity often lead to duplicate payments or stock level mismatches.

### 💡 The Solution: MediLink
**MediLink** is a production-grade, full-stack Healthcare SaaS platform engineered to unify clinical management and patient care into a single, sleek glassmorphic Web App. MediLink bridges patients and clinicians through:
- 🤖 **24/7 AI-Powered Triage & Guidance:** An embedded virtual healthcare assistant driven by **Google Gemini 2.5 Flash** for instant symptom triage, navigation assistance, and medical information guardrails.
- 🩺 **Patient Care Portal:** Self-service appointment scheduling, personal clinical journals, digital prescription ledgers, and an online pharmacy storefront.
- 👨‍⚕️ **Clinical Admin Command Center:** Real-time financial analytics (Recharts), doctor slot management, inventory auto-replenishment tracking, and EMR patient records.
- 🛡️ **ACID Transaction Protocol:** Mongoose database sessions ensuring atomic payment verification, bill settlement, and stock decrementing.

---

## 🏗️ System Architecture & Workflow Diagram

```
+-----------------------------------------------------------------------------------+
|                                  CLIENT LAYER                                     |
|  React 19 SPA (Tailwind CSS v3 Glassmorphism) + Recharts Analytics + Axios Client |
+----------------------------------------+------------------------------------------+
                                         |
                                HTTP / HTTPS (JWT Auth)
                                         |
+----------------------------------------v------------------------------------------+
|                                 BACKEND API SERVER                                |
|     Node.js + Express 5 Router + Helmet Security + IP Rate Limiter Middleware     |
+---------------+----------------------------------------------------+--------------+
                |                                                    |
   +------------v------------+                          +------------v------------+
   |   Google Gemini 2.5 AI  |                          |  MongoDB Atlas Database |
   |  Generative AI SDK Bot  |                          | ACID Transaction Session|
   +-------------------------+                          +-------------------------+
```

---

## 🌐 Live Application Deployment Links

- 🔗 **Public GitHub Repository:** [https://github.com/justatech-sleepy/medilink-ai-healthcare](https://github.com/justatech-sleepy/medilink-ai-healthcare)
- 🚀 **Live Frontend Application (Vercel):** [https://medilink-frontend-puce.vercel.app/](https://medilink-frontend-puce.vercel.app/)
- ⚡ **Live Backend REST API Server (Render):** [https://medilink-backend-tb14.onrender.com](https://medilink-backend-tb14.onrender.com)

---

## 🌟 Comprehensive Feature Set

### 👨‍⚕️ 1. Clinical Administration Portal
- 📊 **Financial & Revenue Analytics:** Interactive visual charts powered by `Recharts` displaying daily clinic collections, payment distributions, and patient registration velocity.
- 📅 **Doctor & Slot Roster System:** Register clinicians, set working schedules, assign departments, and approve/reschedule appointment slots.
- 📦 **Pharmacy Inventory Control:** Live medicine stock levels, low-stock threshold alerts, price adjustments, and batch migration tools (`addStockToMedicines.js`).
- 📁 **Electronic Medical Records (EMR):** Searchable patient registry, digital prescription issuance, medical journal history, and billing ledger audits.
- 🔐 **Multi-Role Access Control:** Secure JWT authentication enforcing Admin vs. Patient role permissions.

### 🩺 2. Patient Care Hub
- 🗓️ **Online Appointment Booking:** Browse verified doctors by department, select preferred date/time slots, and receive instant booking confirmation.
- 💊 **Prescription & Invoice Ledger:** Centralized portal to inspect active digital prescriptions, verify invoice settlement statuses, and process online payments.
- 📓 **Private Clinical Notebook:** Personal medical journal for logging daily symptoms, blood pressure/glucose readings, and private health notes.
- 🛒 **Online Pharmacy Storefront:** Order prescribed medicines online with real-time stock availability indicators.

### 🛡️ 3. Security & Resilience Engineering
- 🪖 **Helmet HTTP Security Headers:** Enforces CSP, X-Frame-Options, X-Content-Type-Options, and XSS Filter.
- 🛑 **Dual-Tier Rate Limiting:**
  - `authLimiter`: 100 requests / 15 minutes to thwart authentication brute-force attempts.
  - `apiLimiter`: 500 requests / 5 minutes to prevent DDoS and API endpoint harvesting.
- 🔄 **Centralized Mongoose Error Handling:** Sanitizes validation errors, invalid ObjectIds (`CastError`), and duplicate key constraints (`code 11000`) without exposing internal server stack traces.

---

## 🤖 The AI Feature — Gemini AI Healthcare Assistant

MediLink integrates **Google Generative AI SDK** using the **Gemini 2.5 Flash** model (`AIChatbot.jsx` + `aiController.js`) to provide an intelligent, conversational virtual care assistant.

### ⚡ AI Capabilities & Guardrails
1. **Context-Aware Platform Navigation:** Answers patient questions on how to schedule appointments, view active prescriptions, or check medicine stock.
2. **General Health & Triage Information:** Explains medical jargon, offers general wellness guidance, and assists with symptom reporting in natural language.
3. **Mandatory Diagnostic Safety Disclaimer:** System prompt explicitly prevents the AI from diagnosing diseases or prescribing medication, instructing patients to consult verified human doctors.
4. **Resilient Fallback Mode:** Operates in demo mode if no `GEMINI_API_KEY` is present, ensuring zero application crashes.

### 📜 AI System Prompt & Instructions
The system prompt is configured in `MediLink_Backend/controllers/aiController.js`:

```javascript
systemInstruction: "You are the MediLink AI Assistant, a helpful virtual assistant on the MediLink healthcare management system. You answer user queries about the platform, explain features, and provide general health information. You MUST include a disclaimer when users ask about symptoms or medical issues, stating that you are not a substitute for professional medical advice and they should consult a doctor. Do NOT prescribe drugs, do NOT diagnose diseases, and do NOT make definitive medical claims."
```

---

## 🧪 ACID Transaction Protocol (Payment & Inventory Workflow)

To prevent race conditions, double-billing, or stock inventory mismatches during concurrent checkouts, payment processing is executed inside **MongoDB Multi-Document Transactions**:

```text
[ Patient Initiates Checkout ]
               │
               ▼
 1. Start Mongoose Database Session & Transaction
               │
               ▼
 2. Verify Bill exists & status is "Pending"?
               ├─► Yes: Continue
               └─► No:  Abort Transaction (Rollback)
               │
               ▼
 3. Verify Payment amount matches Bill total exactly?
               ├─► Yes: Continue
               └─► No:  Abort Transaction (Rollback)
               │
               ▼
 4. Verify sufficient medicine stock is available?
               ├─► Yes: Continue
               └─► No:  Abort Transaction (Rollback)
               │
               ▼
 5. Execute Atomic Operations in Transaction Session:
    ├── A) Create Payment Record in "payments" collection
    ├── B) Mark Bill status as "Paid" in "bills" collection
    └── C) Decrement Stock Quantity in "medicines" collection
               │
               ▼
 6. Commit Transaction & Close Session (Success)
```

---

## 📡 REST API Endpoint Specifications

| Module | Method | Endpoint | Access Level | Description |
| :--- | :---: | :--- | :---: | :--- |
| **Auth** | `POST` | `/api/auth/register` | Public | Register a new patient or staff user |
| **Auth** | `POST` | `/api/auth/login` | Public | Authenticate user and receive JWT token |
| **AI Assistant** | `POST` | `/api/ai/chat` | Authenticated | Send message to Gemini 2.5 AI Assistant |
| **Appointments** | `GET` | `/api/appointments` | Authenticated | Fetch appointments list |
| **Appointments** | `POST` | `/api/appointments` | Patient | Request a new appointment slot |
| **Appointments** | `PUT` | `/api/appointments/:id` | Admin/Doctor | Approve, reschedule, or cancel slot |
| **Bills & Payments**| `GET` | `/api/bills` | Authenticated | Fetch invoices and payment records |
| **Bills & Payments**| `POST` | `/api/payments/pay` | Patient | Execute ACID transactional bill checkout |
| **Pharmacy** | `GET` | `/api/medicines` | Public | List available medicine stocks |
| **Pharmacy** | `POST` | `/api/medicines` | Admin | Add new medicine listing to stock |
| **Clinical Notes**| `GET` | `/api/notes` | Authenticated | View patient clinical notes and journals |

---

## 🛠️ Tech Stack & Service Matrix

| Layer | Technology | Version | Purpose |
| :--- | :--- | :---: | :--- |
| **AI Engine** | `Google Gemini 2.5 Flash` | `v0.24.1` | Triage, health guidance, platform chat assistant |
| **Frontend Framework**| `React` | `v19.2.0` | Concurrent UI rendering, SPA architecture |
| **Routing** | `React Router Dom` | `v7.9.5` | Role-based layout routing and route protection |
| **Styling** | `Tailwind CSS` | `v3.4.10` | Utility-first glassmorphic styling system |
| **Charts & Plots** | `Recharts` | `v3.4.1` | Visual financial analytics & clinic patient plots |
| **Backend Runtime** | `Node.js` + `Express` | `v5.1.0` | ES Module REST API backend router |
| **Database & ODM** | `MongoDB Atlas` + `Mongoose` | `v8.19.0` | Schema validation & ACID transaction sessions |
| **Security & Auth** | `Helmet`, `Rate-Limit`, `JWT`, `Bcrypt` | Latest | Security headers, rate limiting, token auth |
| **Hosting & CI/CD** | `Vercel` (FE), `Render` (BE) | Managed | Live public deployments |

---

## 📸 Screenshots of the Application in Action

### 1. Platform Glassmorphic Interface & Dashboard
![MediLink Landing Page](assets/preview.PNG)
*Figure 1: MediLink Glassmorphic Hero Landing Page & Navigation Bar.*

### 2. Patient Portal & Clinical Care Center
![Patient Care Hub](medilink_frontend/src/assets/Home/img1.jpg)
*Figure 2: Patient Appointment Booking & Medical Care Dashboard.*

### 3. Doctor Consultation & Roster System
![Doctor Roster](medilink_frontend/src/assets/Home/img2.jpg)
*Figure 3: Doctor Consultation Rosters and Medical Department Overview.*

### 4. Pharmacy Storefront & Medicine Stock Management
![Pharmacy Storefront](medilink_frontend/src/assets/Home/img3.jpg)
*Figure 4: Clinical Pharmacy Storefront with Real-Time Stock Indicators.*

---

## 🏁 Installation & Local Setup Guide

### Prerequisites
- **Node.js:** `v18.x` or higher installed
- **npm:** `v9.x` or higher
- **MongoDB:** Local MongoDB instance or MongoDB Atlas cluster connection URI
- **Gemini API Key:** (Optional) Obtain from [Google AI Studio](https://aistudio.google.com/)

### Step 1: Clone the Repository
```bash
git clone https://github.com/justatech-sleepy/medilink-ai-healthcare.git
cd medilink-ai-healthcare
```

### Step 2: Configure Environment Variables

1. **Backend Configuration (`MediLink_Backend/.env`):**
   ```env
   PORT=5000
   MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/medilink
   JWT_SECRET=your_jwt_secret_key_here
   JWT_REFRESH_SECRET=your_jwt_refresh_secret_here
   JWT_EXPIRE=7d
   GEMINI_API_KEY=your_google_gemini_api_key_here
   CORS_ORIGIN=*
   NODE_ENV=development
   ```

2. **Frontend Configuration (`medilink_frontend/.env`):**
   ```env
   REACT_APP_API_URL=http://localhost:5000
   SKIP_PREFLIGHT_CHECK=true
   ```

### Step 3: Install Dependencies
```bash
# Install Backend Dependencies
cd MediLink_Backend
npm install

# Install Frontend Dependencies
cd ../medilink_frontend
npm install
```

### Step 4: Run Inventory Seeding Script
```bash
cd MediLink_Backend
node scripts/addStockToMedicines.js
```

### Step 5: Start Local Development Servers
Run backend and frontend servers in separate terminals:

```bash
# Terminal 1: Backend Server (http://localhost:5000)
cd MediLink_Backend
npm run dev

# Terminal 2: React Frontend (http://localhost:3000)
cd medilink_frontend
npm start
```

---

## 📄 License & Attribution

This project is open-source and licensed under the [MIT License](LICENSE).

**Public Repository:** [https://github.com/justatech-sleepy/medilink-ai-healthcare](https://github.com/justatech-sleepy/medilink-ai-healthcare)  
*Built with ❤️ for the Final Project — Ship Your AI App.*
