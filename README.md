# PulseShield — E-Commerce Fraud Detection

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0F172A,55:1E3A8A,100:047857&height=130&section=header&text=PulseShield&fontSize=44&fontColor=ffffff&desc=Flask%20ML%20Service%20%2B%20Express%20API%20%2B%20MySQL%20%2B%20Realtime%20Dashboard&descSize=15&descAlignY=74" alt="PulseShield header" />

<br/>

<img src="https://img.shields.io/badge/Python-Flask-000000?style=for-the-badge&logo=flask&logoColor=white" />
<img src="https://img.shields.io/badge/Pandas-Data%20Frame-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-Storage-005C84?style=for-the-badge&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/Socket.IO-Realtime-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />

</div>

---

## What This Project Is

**PulseShield** is a full-stack transaction fraud detection application. It sends transaction data to a Flask-based prediction service, stores the result through an Express backend, and supports dashboard updates through Socket.IO.

This README documents only what is visible in this repository.

---

## Architecture

```mermaid
flowchart LR
    A[Frontend] --> B[Express API]
    B --> C[Flask /predict Service]
    C --> D[Model Assets or Fallback Scoring]
    B --> E[(MySQL Database)]
    B --> F[Socket.IO transaction:new]
    F --> A
```

---

## Repository-Backed Features

| Feature | Evidence in project |
|---|---|
| Flask prediction service | `app.py` exposes `/predict` and returns fraud status with probability |
| Model asset loading | `fraud_model.pkl`, `columns.pkl`, and `encoders.pkl` paths are configured through `ml_assets/` |
| Fallback scoring | Rule-based scoring runs if model files are unavailable |
| Express backend | `backend/server.js` starts the API server and serves frontend files |
| MySQL storage | `backend/config/mysql.js` initializes database tables |
| Auth routes | `/api/auth/signup` and `/api/auth/login` routes are available |
| Protected transactions | Transaction routes use auth middleware |
| Realtime updates | New predictions emit `transaction:new` through Socket.IO |
| CSV export | Transaction records can be exported as CSV |

---

## Tech Stack

| Layer | Stack |
|---|---|
| ML Service | Python, Flask, Flask-CORS, Pandas, NumPy, Scikit-learn, Pickle |
| Backend | Node.js, Express.js, Axios, CORS, dotenv |
| Auth | JSON Web Token, bcryptjs |
| Database | MySQL, mysql2 |
| Realtime | Socket.IO |
| Frontend | HTML, CSS, JavaScript, Bootstrap, Tailwind CSS |

---

## Project Structure

```text
.
├── app.py
├── requirements.txt
├── ml_assets/
│   ├── fraud_model.pkl
│   ├── columns.pkl
│   └── encoders.pkl
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── config/
│   │   └── mysql.js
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

## Prediction Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Frontend
    participant API as Express API
    participant ML as Flask ML Service
    participant DB as MySQL
    participant Socket as Socket.IO

    User->>UI: Submit transaction
    UI->>API: POST transaction payload
    API->>ML: Forward features to /predict
    ML-->>API: Return fraud + probability
    API->>DB: Save transaction
    API->>Socket: Emit transaction:new
    API-->>UI: Return prediction result
```

---

## API Routes

| Method | Endpoint | Purpose | Auth Required |
|---|---|---|---|
| POST | `/api/auth/signup` | Create user account | No |
| POST | `/api/auth/login` | Login user | No |
| POST | `/api/transactions/predict` | Predict and save transaction | Yes |
| GET | `/api/transactions` | Fetch transactions | Yes |
| GET | `/api/transactions?fraudOnly=true` | Fetch fraud-only records | Yes |
| GET | `/api/transactions/stats/summary` | Fetch dashboard stats | Yes |
| GET | `/api/transactions/export/csv` | Export transaction CSV | Yes |
| GET | `/health` | Check backend health | No |

---

## Sample Transaction Payload

```json
{
  "userId": "USR-2048",
  "amount": 4999,
  "location": "Mumbai",
  "device": "mobile",
  "time": "2026-04-18T12:00"
}
```

---

## Environment Setup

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

---

## Run Locally

### 1. Start Flask ML Service

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Service URL:

```text
http://127.0.0.1:5001
```

### 2. Start Express Backend

```bash
cd backend
npm install
npm run dev
```

Backend URL:

```text
http://localhost:5000
```

### 3. Open Frontend

```text
http://localhost:5000
```

---

## Testing Checklist

- [ ] MySQL is running
- [ ] Flask service is running on port `5001`
- [ ] Express backend is running on port `5000`
- [ ] Signup works
- [ ] Login returns a JWT token
- [ ] Authenticated transaction prediction works
- [ ] Prediction result is saved in MySQL
- [ ] Socket.IO emits new transaction events
- [ ] CSV export returns transaction data

---

## Notes

- If model assets are missing, the app uses fallback rule-based scoring.
- The backend expects MySQL credentials through `.env`.
- This repository does not currently define a license.
