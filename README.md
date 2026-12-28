# 🧠 Synapse

A real-time collaborative whiteboard platform that enables users to create secure whiteboards, share invite links, and draw together in real time.

---

## ✨ Features

* 🔐 User authentication with JWT
* 🎨 Real-time collaborative drawing
* 🏠 Create and join whiteboard rooms
* 🔒 Public and private rooms with optional passwords
* 🔗 Shareable invite links
* 👥 Live room participation and user presence
* ⚡ Redis-powered WebSocket scaling
* 🐳 Dockerized application architecture
* ☁️ CD via GitHub Actions to AWS EC2, with Nginx and PM2

---

## 📈 How It Scales

Each server instance only holds the WebSocket connections of the users connected to it, so a single instance cannot broadcast a drawing stroke to everyone in a room. Synapse uses the Socket.IO Redis adapter with pub/sub: when one instance receives a stroke, it publishes the event to Redis, and every other instance receives it and forwards it to its own connected users. That way rooms stay in sync no matter which instance a user landed on, and the backend can run as multiple instances behind Nginx.

## 🛠️ Tech Stack

### Frontend

* React
* TypeScript
* Vite
* Socket.IO Client

### Backend

* Node.js
* Express
* TypeScript
* Socket.IO
* JWT Authentication

### Infrastructure

* Redis
* Docker
* Docker Compose
* AWS EC2
* Nginx
* PM2
* GitHub Actions (CD to AWS EC2)

---

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/Balogun-Angel/synapse-whiteboard.git
cd synapse-whiteboard
```

Install dependencies:

```bash
cd server
npm install

cd ../client
npm install
```

Run the application:

```bash
docker compose up --build
```

Frontend:

```text
http://localhost:8080
```

Backend:

```text
http://localhost:5000
```

---

## 🔐 Environment Variables

Create a `.env` file inside the `server` directory:

```env
DATABASE_URL=
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=
REDIS_URL=redis://redis:6379
```

---

## 🧩 A Hard Problem: Keeping Every Canvas in Sync

Real-time drawing breaks in subtle ways: strokes arrive out of order, users join mid-drawing, and private rooms need password checks before anyone sees the canvas. I handled room membership and presence on the server, gated private rooms behind passwords and invite links, and used Redis pub/sub so events reach users across instances instead of only the ones sharing a single server.

## 🔮 Future Improvements

* Whiteboard persistence
* Cursor indicators
* Export as PNG/PDF
* Infinite canvas
* Whiteboard history

---

## 👩‍💻 Author

**Angel Balogun**

GitHub: https://github.com/Balogun-Angel
