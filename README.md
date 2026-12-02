# School Bus Tracking System

A real-time School Bus Tracking System designed to improve student transportation safety, communication, and transparency. It helps schools, parents, drivers, and conductors coordinate transportation activities through live bus tracking, QR-based student check-ins, and instant notifications.

## Project Overview

The School Bus Tracking System provides a digital platform for monitoring school buses and managing student transportation. Parents can stay informed about bus movements, while school administrators and transportation staff can manage daily transportation activities more efficiently.

## Project Objectives

- Improve student transportation safety.
- Provide real-time bus location tracking.
- Keep parents informed about student boarding and dropping.
- Enable quick communication during emergencies.
- Digitize transportation monitoring and management.

## Project Structure

```text
School-bus-Tracking-System-/
├── backend/         # Node.js + Express backend
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── frontend/        # React + Vite frontend
│   ├── src/
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## Technologies Used

### Frontend
- React.js
- Vite
- JavaScript
- React Router DOM
- Axios
- Leaflet and React Leaflet
- Socket.IO Client
- HTML5 QR Code
- Lucide React

### Backend
- Node.js
- Express.js
- Socket.IO
- JSON Web Token (JWT)
- bcryptjs
- CORS
- UUID
- QRCode

### Maps and Location
- OpenStreetMap
- Leaflet

## Key Features

1. **Live Bus Location Tracking** – Real-time GPS location sharing with map integration using OpenStreetMap.
2. **QR Code Check-In** – Camera-based QR scanning to record student boarding and dropping.
3. **Parent Notifications** – Real-time transportation updates and alerts using Socket.IO.
4. **SOS Emergency Alert** – Emergency alert functionality for notifying relevant stakeholders.
5. **Driver Details** – View driver profiles, contact information, and license details.
6. **Feedback System** – Star ratings and comments with an administrative view.

## Quick Start – Local Development

### Prerequisites
- Node.js and npm installed.
- Git installed.
- A code editor such as Visual Studio Code.

### Step 1: Clone the Repository

```bash
git clone https://github.com/deepaksharma180308-cloud/School-bus-Tracking-System-.git
cd School-bus-Tracking-System-
```

### Step 2: Install Backend Dependencies

```bash
cd backend
npm install
```

### Step 3: Configure Environment Variables

Check `backend/.env.example` and create a `.env` file in the backend directory with the required environment variables.

Do not upload your actual `.env` file or secret keys to GitHub.

### Step 4: Start the Backend

Open Terminal 1:

```bash
cd backend
npm run dev
```

The backend is expected to run on port 5000, subject to the configuration in `server.js`.

You can also use:

```bash
npm start
```

### Step 5: Install and Start the Frontend

Open Terminal 2 from the project root:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your terminal. The default Vite development URL is:

```text
http://localhost:5173
```

The configured URL may differ if `vite.config.js` specifies another port.

## Demo Login Credentials

| Role | Email | Password |
|---|---|---|
| Admin | admin@school.com | admin123 |
| Driver | driver@school.com | driver123 |
| Conductor | conductor@school.com | conductor123 |
| Parent 1 | parent1@school.com | parent123 |
| Parent 2 | parent2@school.com | parent123 |

**Note:** These should be test-only credentials. Never publish real user passwords or production credentials.

## Deployment

### Backend Deployment
The backend can be deployed using a Node.js-compatible hosting provider.

General steps:
1. Connect your GitHub repository to your hosting provider.
2. Set the backend root directory to `backend/`.
3. Configure the required environment variables.
4. Set the start command to `npm start`.
5. Deploy the backend.

### Frontend Deployment
The frontend can be deployed using Vercel or Netlify.

General steps:
1. Import your GitHub repository.
2. Set the root directory to `frontend/`.
3. Configure the production backend API URL using the environment variable expected by your frontend code.
4. Build the frontend using `npm run build`.
5. Deploy the application.

## Future Enhancements

- More detailed transportation analytics.
- Improved route management.
- Additional parent communication features.
- Enhanced emergency response workflows.

## Author

**Deepak Sharma**

B.Tech – Artificial Intelligence and Machine Learning

GitHub: https://github.com/deepaksharma180308-cloud

---

**Project:** School Bus Tracking System

**Purpose:** Making school transportation safer, smarter, and more transparent.
