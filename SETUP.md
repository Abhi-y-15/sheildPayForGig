# ShieldPay - Setup & Running Guide

## Prerequisites
- Node.js 18+ installed
- MongoDB 4.4+ running locally or MongoDB Atlas URI configured
- npm or yarn package manager

## Installation

### 1. Frontend Setup
```bash
cd ShieldPay-main
npm install
```

### 2. Backend Setup
```bash
cd server
npm install
```

### 3. MongoDB Setup
The backend expects MongoDB to be running on `mongodb://127.0.0.1:27017/shieldpay`

**Option A: Local MongoDB**
- Install MongoDB Community Edition
- Start MongoDB service
- Verify connection

**Option B: MongoDB Atlas**
- Create a cluster on MongoDB Atlas
- Update `.env` file with your connection URI:
```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/shieldpay
```

## Running the Application

### Start Backend Server
```bash
cd server
npm run dev
```
Backend will run on `http://127.0.0.1:5000`

### Seed Database (First Time Only)
In a separate terminal:
```bash
cd server
node seedAdmin.js      # Creates admin user (phone: 9999999999, password: admin123)
node seedPlans.js      # Creates insurance plans
```

### Start Frontend Dev Server
In another terminal:
```bash
npm run dev
```
Frontend will run on `http://localhost:5173`

## API Endpoints

### Authentication
- `POST /api/register` - Register new user
- `POST /api/login` - Login user
- `GET /api/me` - Get current user (requires Bearer token)

### User Management
- `GET /api/users` - Get all users (Admin only)
- `PUT /api/users/:id` - Update user (Admin only)
- `PUT /api/users/me/plan` - Update personal plan

### Plans
- `GET /api/plans` - Get all active plans

### Analytics
- `GET /api/public/stats` - Public statistics
- `GET /api/admin/stats` - Admin statistics (Admin only)

## Admin Credentials
- **Phone/Username**: 9999999999
- **Password**: admin123

## Default Plans
- **Shield Lite**: ₹49/week, ₹1,500 coverage
- **Shield Pro**: ₹99/week, ₹3,000 coverage
- **Shield Max**: ₹179/week, ₹6,000 coverage

## Troubleshooting

### Backend Connection Error
- Ensure backend is running on port 5000
- Check MongoDB connection
- Verify `.env` file is configured

### TypeScript Errors
```bash
cd ShieldPay-main
npx tsc --noEmit
```

### Port Already in Use
- Frontend: Change port in `vite.config.ts`
- Backend: Change PORT in `.env` file

## Build for Production
```bash
npm run build
```

## Project Structure
```
ShieldPay-main/
├── server/               # Backend (Express.js + MongoDB)
│   ├── models/          # Mongoose schemas
│   ├── server.js        # Main API server
│   ├── seedAdmin.js     # Admin seeder
│   └── seedPlans.js     # Plans seeder
├── src/                 # Frontend (React + TypeScript)
│   ├── components/      # Reusable components
│   ├── pages/          # Page components
│   └── App.tsx         # Main app component
└── vite.config.ts      # Vite configuration
```

## Features
- User authentication with JWT
- Insurance plan management
- Claims tracking dashboard
- Admin analytics
- Weather-based disruption detection
- Real-time notifications
