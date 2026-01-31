# Pokedex Backend API

Scalable Node.js + Express + MongoDB backend for Pokedex Flutter app.

## Project Structure

```
pokedex_backend/
├── src/
│   ├── config/          # Database & app configuration
│   ├── controllers/     # Business logic
│   ├── middleware/      # Validation & auth middleware
│   ├── models/          # MongoDB models
│   ├── routes/          # API routes
│   ├── utils/           # Helper functions
│   └── server.js        # Entry point
├── .env                 # Environment variables
├── .gitignore
├── package.json
└── README.md
```

## Local Setup

### 1. Install MongoDB

```bash
# macOS
brew install mongodb-community
brew services start mongodb-community

# Verify
mongosh
```

### 2. Install Dependencies

```bash
cd pokedex_backend
npm install
```

### 3. Configure Environment

Edit `.env` file and change `JWT_SECRET` to a secure random string.

### 4. Run Server

```bash
# Production
npm start

# Development (auto-reload)
npm run dev
```

Server runs at `http://localhost:3000`

### 5. Test API

```bash
# Register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"password123"}'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"password123"}'
```

## Deploy to Render

### Step 1: Push to GitHub

```bash
cd pokedex_backend
git init
git add .
git commit -m "Initial commit"

# Create new repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/pokedex-backend.git
git branch -M main
git push -u origin main
```

### Step 2: Create MongoDB on Render

1. Go to https://render.com (sign up if needed)
2. Click **New** → **MongoDB**
3. Settings:
   - Name: `pokedex-db`
   - Plan: **Free**
4. Click **Create Database**
5. Copy the **Internal Connection String** (looks like: `mongodb://...`)

### Step 3: Deploy Web Service

1. Click **New** → **Web Service**
2. Connect your GitHub repository
3. Settings:
   - Name: `pokedex-backend`
   - Environment: **Node**
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Plan: **Free**

4. **Environment Variables** (click "Add Environment Variable"):
   ```
   NODE_ENV = production
   MONGODB_URI = <paste your MongoDB connection string>
   JWT_SECRET = pokedex_secret_key_2024_change_this
   JWT_EXPIRE = 7d
   PORT = 3000
   ```

5. Click **Create Web Service**

### Step 4: Wait for Deployment

- First deploy takes 2-3 minutes
- You'll get a URL like: `https://pokedex-backend.onrender.com`

### Step 5: Test Deployed API

```bash
curl https://pokedex-backend.onrender.com
```

### Step 6: Update Flutter App

Open `lib/services/auth/auth_service.dart` and update:

```dart
static const String _baseUrl = 'https://pokedex-backend.onrender.com/api/auth';
```

## API Endpoints

### Authentication

- `POST /api/auth/register` - Register new user
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }
  ```

- `POST /api/auth/login` - Login user
  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```

### Response Format

```json
{
  "success": true,
  "message": "Login successful",
  "user": {
    "id": "user_id",
    "name": "John Doe",
    "email": "john@example.com",
    "token": "jwt_token_here"
  }
}
```

## Adding New APIs

### 1. Create Model

```javascript
// src/models/Pokemon.js
const mongoose = require('mongoose');

const pokemonSchema = new mongoose.Schema({
  name: String,
  type: String
});

module.exports = mongoose.model('Pokemon', pokemonSchema);
```

### 2. Create Controller

```javascript
// src/controllers/pokemonController.js
exports.getAll = async (req, res) => {
  // Your logic here
};
```

### 3. Create Route

```javascript
// src/routes/pokemon.js
const express = require('express');
const router = express.Router();
const pokemonController = require('../controllers/pokemonController');

router.get('/', pokemonController.getAll);

module.exports = router;
```

### 4. Register Route

```javascript
// src/server.js
app.use('/api/pokemon', require('./routes/pokemon'));
```

## Security Features

- Helmet.js for security headers
- Rate limiting (100 requests per 15 minutes)
- Password hashing with bcrypt
- JWT authentication
- Input validation
- CORS enabled

## Notes

- Free Render tier sleeps after 15 min inactivity (first request takes ~30s)
- MongoDB free tier: 512MB storage
- For production, upgrade to paid plans
