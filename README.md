# ServeNest

**Hyperlocal Service Booking for Tier 2 & 3 India**

> "Bridging the gap between skilled hands and those who need them"

ServeNest is a full-stack home services marketplace for Tier 2/3 Tamil Nadu, connecting verified, rated local service providers (electricians, plumbers, mechanics, etc.) 
With customers — register → search → book → pay → rate — backed by an AI-powered assistant.

## Problem

Skilled workers in Tier 2/3 India have no online presence, no verification, and no transparent pricing. 
Existing apps don't solve this: Justdial is just a directory, Urban Company barely operates outside metros, and WhatsApp Business has no ratings or trust layer. 
ServeNest is the first platform combining verification, ratings, and bookable home services for this market.

## Features

- 🤖 AI-powered service assistant (Google Gemini API)
- ✅ Aadhaar-based provider verification + admin approval
- 📅 Real-time booking & management
- ⭐ Rating & review engine
- 💰 Transparent pricing
- 💳 Online payment + Cash on Delivery

## Tech Stack

- **Frontend:** React.js, React Router DOM, Axios, Tailwind CSS
- **Backend:** Node.js, Express.js
- **Database:** SQLite (`better-sqlite3`)
- **Auth:** Google OAuth, JWT, bcrypt
- **AI:** Google Gemini API
- **File Handling:** Multer

## Project Structure

```
ServeNest/
├── front-end/   # React app (customer, provider, admin views)
└── back-end/    # Node.js + Express API server
```

## Getting Started

```bash
git clone https://github.com/SakthiSreya/ServeNest.git
cd ServeNest

# backend
cd back-end && npm install

# frontend
cd ../front-end && npm install
```

Create a `.env` in `back-end/`:
```
PORT=5000
JWT_SECRET=your_jwt_secret
GOOGLE_CLIENT_ID=your_google_oauth_client_id
GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
GEMINI_API_KEY=your_google_gemini_api_key
```

Run both servers:
```bash
cd back-end && npm start
cd front-end && npm start
```

## Author

**Sakthi Sreya S** — CSE (Cyber Security)
