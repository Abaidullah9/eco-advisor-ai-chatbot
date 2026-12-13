# Eco Advisor AI Chatbot

An AI-powered environmental guidance chatbot built with **Node.js**, **Express**, and **OpenRouter**, paired with a lightweight static web frontend.

## Features
- Conversational sustainability and eco-friendly living assistant (`POST /chat`) backed by OpenRouter Chat Completions API.
- Express backend serving static frontend assets from `public/` with CORS enabled.
- Environment-based API key configuration via `dotenv` (`OPENROUTER_API_KEY`).

## Tech Stack
- **Backend:** Node.js, Express, `node-fetch`, `cors`, `dotenv`
- **Frontend:** HTML, CSS, JavaScript (`public/`)
- **AI Integration:** OpenRouter API

## Setup
```bash
npm install
```
Create a `.env` file with:
```env
OPENROUTER_API_KEY=your_openrouter_api_key
```
Then run:
```bash
npm start
```
The server starts on `http://localhost:3000`.
