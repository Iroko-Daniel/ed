# Dani Tech - Complete Setup Instructions

## Overview
Dani Tech is a modern technology company website built with:
- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js, Express
- **Database**: MongoDB

---

## Prerequisites

Before running the project, ensure you have:

1. **Node.js** (v14 or higher) - [Download](https://nodejs.org)
2. **MongoDB** - Either:
   - Local MongoDB installation [Download](https://www.mongodb.com/try/download/community)
   - OR MongoDB Atlas cloud account [Sign up](https://www.mongodb.com/atlas)

---

## Installation Steps

### Step 1: Install Backend Dependencies
```bash
cd backend
npm install
```

### Step 2: Configure MongoDB Connection

**Option A: Local MongoDB**
1. Make sure MongoDB is running locally
2. The default connection in `.env` works:
   ```
   MONGODB_URI=mongodb://localhost:27017/danitech
   ```

**Option B: MongoDB Atlas (Cloud)**
1. Create an account at [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Create a new cluster
3. Get your connection string
4. Update the `.env` file:
   ```
   MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/danitech
   ```

---

## Running the Application

### Step 3: Start the Server
```bash
cd backend
npm start
```

You should see:
```
✅ Connected to MongoDB
🚀 Dani Tech server running on http://localhost:3000
```

### Step 4: Open the Website
Open your browser and navigate to: **http://localhost:3000**

---

## Features

### Frontend Features
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Smooth scrolling navigation
- ✅ Animated statistics counter
- ✅ Contact form with validation
- ✅ Newsletter subscription
- ✅ Portfolio showcase
- ✅ Modern gradient styling

### Backend Features
- ✅ RESTful API endpoints
- ✅ MongoDB database integration
- ✅ Contact form submissions stored in database
- ✅ Newsletter subscription management
- ✅ Static file serving

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/contacts` | Get all contact messages |
| POST | `/api/contacts` | Submit a contact message |
| DELETE | `/api/contacts/:id` | Delete a contact message |
| POST | `/api/subscribe` | Subscribe to newsletter |
| GET | `/api/subscribers` | Get all subscribers |

---

## Project Structure

```
dani-tech/
├── backend/
│   ├── package.json      # Backend dependencies
│   ├── server.js        # Express server & MongoDB models
│   └── .env             # Environment variables
│
└── public/
    ├── index.html       # Main HTML page
    ├── styles.css       # All styling
    ├── script.js        # Frontend JavaScript
    └── favicon.ico      # Website icon
```

---

## Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running: `mongod`
- Check your connection string in `.env`
- For MongoDB Atlas, whitelist your IP address

### Port Already in Use
If port 3000 is busy, change it in `backend/.env`:
```
PORT=3001
```

### Dependencies Issues
```bash
rm -rf backend/node_modules backend/package-lock.json
cd backend && npm install
```

---

## Production Deployment

For production:

1. Update `.env` with production MongoDB URI
2. Optionally change the port:
   ```
   PORT=80
   ```
3. Use a process manager like PM2:
   ```bash
   npm install -g pm2
   pm2 start backend/server.js
   ```

---

## Support

For issues or questions:
- Email: hello@danitech.com
- Website: http://localhost:3000

---

© 2024 Dani Tech. All rights reserved.
