# Prediction Maker AI – Full-Stack (Client + Server)

This zip contains a React client and a Node.js/Express server that calls the Gemini API.

## Quick Start

### 1) Server
```bash
cd server
cp .env.example .env
# put your key in .env
npm install
npm start
```
The server runs at `http://localhost:5001`.

### 2) Client
```bash
cd ../client
npm install
npm start
```
The app opens at `http://localhost:3000` and calls the server at `http://localhost:5001/api/predict`.

> Optional: Set a custom server URL:
Create `.env` in `client/` with:
```
REACT_APP_SERVER_URL=http://localhost:5001/api/predict
```

## Notes
- Tailwind styles are provided via the official CDN in `public/index.html` for quick start.
- Do **not** commit your real `.env` with API keys.
