# 🎰 Virtual Casino

European roulette web app with user accounts and **virtual money only**. Academic project.

**[Live demo](https://casino-virtual-e4jo.onrender.com)** (the first load may take a while)

> The app interface is in Spanish.
> This is a demo: please **don't enter real personal data** (name, RUT, email or passwords you use elsewhere).

## Features

- Sign up and login with JWT and hashed passwords
- European roulette (0-36): number, color, even/odd, high/low, dozen and column bets
- Virtual deposits and withdrawals
- Balance and transaction history

## Tech stack

Node.js · Express · MongoDB (Mongoose) · Handlebars · HTML, CSS and JavaScript

## Run it locally

You need Node.js and a MongoDB database (for example, a free MongoDB Atlas cluster).

```bash
git clone https://github.com/Chrisp-20/ProyectoWeb.git
cd ProyectoWeb/Backend
npm install
```

Create a `.env` file inside `Backend/`:

```env
MONGODB_URI=your_connection_string
JWT_SECRET=a_long_random_string
PORT=3000
```

Start the server:

```bash
node index.js
```

Then open http://localhost:3000
