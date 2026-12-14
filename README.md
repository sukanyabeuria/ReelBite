# ReelBite

ReelBite is a full-stack short-form food video discovery web application built with React, Vite, Node.js, Express, MongoDB, and ImageKit. Food partners can upload short vertical food videos, and users can browse the reel feed, like and save items, and view food partner profiles.

## Tech Stack

- **Frontend:** React 19, Vite 7, React Router DOM 7, Axios
- **Backend:** Node.js, Express 5, MongoDB with Mongoose 8
- **Authentication:** JWT (`jsonwebtoken`) stored in HTTP cookies, password hashing with `bcryptjs`
- **Media Storage:** Multer (memory storage) + ImageKit

## Project Structure

```text
ReelBite/
├── backend/
│   ├── server.js
│   ├── .env.example
│   ├── package.json
│   └── src/
│       ├── app.js
│       ├── controllers/
│       ├── db/
│       ├── middlewares/
│       ├── models/
│       ├── routes/
│       └── services/
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── components/
│       ├── pages/
│       │   ├── auth/
│       │   ├── food-partner/
│       │   └── general/
│       ├── routes/
│       └── styles/
└── vdeos/                  # Sample food video clips (.mp4)
```

## Prerequisites

- Node.js (v18+ recommended) and npm
- MongoDB connection string
- ImageKit account (public key, private key, and URL endpoint)

## Environment Variables

Create a `.env` file inside `backend/` based on [`backend/.env.example`](backend/.env.example):

```env
JWT_SECRET=your_jwt_secret
MONGODB_URI=your_mongodb_connection_string
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/sukanyabeuria/ReelBite.git
cd ReelBite
```

### 2. Start the backend server

```bash
cd backend
npm install
node server.js
```

The backend runs on `http://localhost:3000` with CORS configured for `http://localhost:5173`.

### 3. Start the frontend development server

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## Frontend Routes

| Route | Description |
| --- | --- |
| `/` | Home food reel feed |
| `/saved` | Saved food reels |
| `/register` | Choose registration type (User or Food Partner) |
| `/user/register` | User registration |
| `/user/login` | User login |
| `/food-partner/register` | Food partner registration |
| `/food-partner/login` | Food partner login |
| `/create-food` | Upload a new food video (Food Partner) |
| `/food-partner/:id` | Food partner profile page |

## API Endpoints

### Auth (`/api/auth`)

- `POST /api/auth/user/register` — Register a user
- `POST /api/auth/user/login` — Log in a user
- `GET /api/auth/user/logout` — Log out a user
- `POST /api/auth/food-partner/register` — Register a food partner
- `POST /api/auth/food-partner/login` — Log in a food partner
- `GET /api/auth/food-partner/logout` — Log out a food partner

### Food (`/api/food`)

- `POST /api/food/` — Create a food item with video upload (Food Partner auth, multipart field `mama`)
- `GET /api/food/` — Fetch food items (User auth)
- `POST /api/food/like` — Toggle like on a food item (User auth)
- `POST /api/food/save` — Toggle save on a food item (User auth)
- `GET /api/food/save` — Get saved food items (User auth)

### Food Partner (`/api/food-partner`)

- `GET /api/food-partner/:id` — Get food partner profile by ID (User auth)
