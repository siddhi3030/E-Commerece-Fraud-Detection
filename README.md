# PulseShield — E-Commerce Fraud Detection

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:111827,50:1E3A8A,100:0F766E&height=120&section=header&text=PulseShield&fontSize=42&fontColor=ffffff&desc=Real-time%20ML-powered%20fraud%20detection%20for%20e-commerce%20transactions&descSize=15&descAlignY=72" alt="PulseShield header" />

<br/>

<img src="https://img.shields.io/badge/Python-Flask-000000?style=for-the-badge&logo=flask&logoColor=white" />
<img src="https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/ML-Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Database-MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/Realtime-Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />

</div>

---

## Overview

**PulseShield** is a full-stack fraud detection application that scores e-commerce transactions in real time and displays prediction activity through a responsive analytics dashboard.

The project is structured as a practical ML-powered web system:

- A **Flask ML service** loads model assets and returns fraud decisions with probability scores.
- A **Node.js/Express backend** manages authentication, protected transaction routes, analytics, and CSV export.
- A **MySQL database** stores users and transaction records.
- **Socket.IO** pushes new transaction events to the dashboard in real time.
- The frontend uses **HTML, CSS, JavaScript, Bootstrap, and Tailwind CSS**.

---

## Architecture

```mermaid
flowchart LR
    U[User] --> F[Frontend Dashboard]
    F --> API[Express API]
    API --> AUTH[JWT Auth]
    API --> DB[(MySQL)]
    API --> ML[Flask ML Service]
    ML --> MODEL[Model Assets]
    API --> WS[Socket.IO Events]
    WS --> F
```

---

## Features

| Area | Capability |
|---|---|
| Fraud Prediction | Scores transactions using the Flask ML service with fallback rule-based scoring when model assets are unavailable |
| Authentication | Provides signup/login flow with JWT-protected transaction routes |
| Real-Time Dashboard | Emits new transaction events through Socket.IO |
| Analytics | Shows transaction totals, fraud count, legitimate count, average probability, and recent probability chart data |
| Storage | Persists user and transaction data in MySQL |
| Export | Exports transaction history as CSV |
| Frontend | Provides a responsive browser UI with dashboard interaction |

---

## Tech Stack

| Layer | Tools |
|---|---|
| ML Service | Python, Flask, Pandas, NumPy, Scikit-learn |
| Backend API | Node.js, Express.js, Axios |
| Authentication | JWT, bcryptjs |
| Realtime | Socket.IO |
| Database | MySQL, mysql2 |
| Frontend | HTML, CSS, JavaScript, Bootstrap, Tailwind CSS |

---

## Project Structure

```text
.
├── app.py                         # Flask ML prediction service
├── requirements.txt               # Python dependencies
├── ml_assets/                     # Model, columns, and encoder pickle files
├── backend/
│   ├── server.js                  # Express server and Socket.IO setup
│   ├── package.json               # Node.js dependencies and scripts
│   ├── config/
│   │   └── mysql.js               # MySQL connection and table initialization
│   ├── controllers/
│   │   ├── authController.js
│   │   └── transactionController.js
│   ├── middleware/
│   │   └── auth.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── transactionRoutes.js
│   └── storage/
│       └── mysqlStorage.js
└── frontend/
    ├── index.html
    ├── dashboard.html
    ├── styles.css
    └── script.js
```

---

## Prerequisites

Install these before running the project:

- Node.js 16+
- npm 8+
- Python 3.8+
- MySQL Server

---

## Environment Variables

Create `backend/.env`:

```env
PORT=5000
NODE_ENV=development

DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=fraud_detection

JWT_SECRET=replace_with_a_secure_secret
FLASK_API_URL=http://127.0.0.1:5001/predict
```

The backend initializes the required MySQL database and tables during startup.

---

## Run Locally

### 1. Start the Flask ML Service

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Flask runs on:

```text
http://127.0.0.1:5001
```

### 2. Start the Express Backend

```bash
cd backend
npm install
npm run dev
```

Express runs on:

```text
http://localhost:5000
```

### 3. Open the App

```text
http://localhost:5000
```

---

## API Reference

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| POST | `/api/auth/signup` | Create a user account | No |
| POST | `/api/auth/login` | Login and receive token | No |
| POST | `/api/transactions/predict` | Score and save a transaction | Yes |
| GET | `/api/transactions` | Fetch transaction history | Yes |
| GET | `/api/transactions?fraudOnly=true` | Fetch only fraud-flagged transactions | Yes |
| GET | `/api/transactions/stats/summary` | Fetch dashboard statistics | Yes |
| GET | `/api/transactions/export/csv` | Export transactions as CSV | Yes |
| GET | `/health` | Check backend status | No |

---

## Sample Prediction Payload

```json
{
  "userId": "USR-2048",
  "amount": 4999,
  "location": "Mumbai",
  "device": "mobile",
  "time": "2026-04-18T12:00"
}
```

Expected response shape from the ML service:

```json
{
  "fraud": false,
  "probability": 0.42
}
```

---

## ML Scoring Flow

```mermaid
sequenceDiagram
    participant UI as Frontend
    participant API as Express API
    participant ML as Flask ML Service
    participant DB as MySQL
    participant WS as Socket.IO

    UI->>API: Submit transaction
    API->>ML: Send transaction features
    ML-->>API: Return fraud result + probability
    API->>DB: Save transaction
    API->>WS: Emit transaction:new
    API-->>UI: Return saved prediction
```

The Flask service uses trained pickle assets when available:

- `fraud_model.pkl`
- `columns.pkl`
- `encoders.pkl`

If model assets are missing or fail to load, the service falls back to rule-based scoring so the application remains testable.

---

## Testing Checklist

- [ ] MySQL server is running
- [ ] Flask service is active on port `5001`
- [ ] Express backend is active on port `5000`
- [ ] Signup creates a user
- [ ] Login returns a JWT token
- [ ] Transaction prediction creates a database record
- [ ] Dashboard receives live transaction updates
- [ ] CSV export downloads transaction records

---

## Troubleshooting

| Problem | Check |
|---|---|
| Backend cannot start | Verify MySQL is running and `.env` credentials are correct |
| Prediction route fails | Confirm Flask is running on `http://127.0.0.1:5001` |
| Protected routes fail | Login again and verify the JWT token is being sent |
| Dashboard does not update | Confirm the backend server and Socket.IO connection are active |
| Model files missing | Add pickle assets to `ml_assets/` or use fallback scoring for testing |

---

## Learning Outcomes

This project demonstrates:

- Integrating ML inference into a web application
- Separating prediction logic from application logic
- Designing REST APIs for transaction workflows
- Using JWT authentication for protected routes
- Persisting users and transactions in MySQL
- Building real-time dashboard behavior with Socket.IO

---

## License

This repository currently does not define a license. Add one before reusing or distributing the project.
