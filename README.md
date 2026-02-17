# 🚀 Real-Time Chat Application
### WebSockets + Event-Driven Architecture + Scalable Backend

A production-ready real-time chat application built using **React.js, Node.js, Express.js, Socket.IO, MongoDB, and Redis**.

This project demonstrates scalable WebSocket communication, event-driven backend design, real-time presence tracking, and distributed message handling using Redis Pub/Sub.

---

## 📌 Features

- 🔐 JWT-based Authentication
- 💬 Real-Time Messaging using Socket.IO
- 🟢 Online / Offline User Presence Tracking
- ✍️ Typing Indicators
- 💾 Message Persistence using MongoDB
- ⚡ Redis Pub/Sub for Horizontal Scalability
- 🧱 Modular Backend Architecture
- 🐳 Docker Support
- 📦 Clean, Production-Ready Folder Structure

---

## 🏗️ Tech Stack

### Frontend
- React.js
- Context API
- Socket.IO Client
- Axios

### Backend
- Node.js
- Express.js
- Socket.IO
- MongoDB (Mongoose)
- Redis

---

## 🧠 Architecture Overview

The application follows an event-driven architecture for real-time communication.

Client (React)  
↕ WebSocket (Socket.IO)  
Server (Node + Express)  
↕  
MongoDB (Message Persistence)  
Redis (Pub/Sub + Presence Management)

---

## 🔄 Event-Driven Message Flow

1. Client emits `message:send`
2. Server validates and stores message in MongoDB
3. Server publishes event using Redis
4. Recipient receives `message:receive`
5. UI updates instantly

---

## 📂 Project Structure

```
real-time-chat-app/
│
├── client/                         # React Frontend
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── services/
│   │   └── utils/
│   └── package.json
│
├── server/                         # Node Backend
│   ├── config/
│   │   ├── db.js
│   │   ├── redis.js
│   │   └── socket.js
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── sockets/
│   ├── services/
│   ├── middlewares/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## ⚙️ Installation Guide

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/mohdsaifulhaq18/real-time-chat-app.git
cd real-time-chat-app
```

---

### 2️⃣ Backend Setup (Development Mode)

```bash
cd server
npm install
```

Create a `.env` file inside the `server/` directory:

```env
PORT=5000
MONGO_URI=dummy_connection_string
JWT_SECRET=development_secret_key
REDIS_HOST=localhost
REDIS_PORT=6379
```

> ⚠️ Note:  
> MongoDB and Redis are not required if you are currently testing frontend or socket structure only.  
> These are placeholder values for development purposes.

Start backend server:

```bash
npm run dev
```

The backend will run at:

```
http://localhost:5000
```

---

### 3️⃣ Frontend Setup

Open a new terminal:

```bash
cd client
npm install
npm start
```

Frontend will run at:

```
http://localhost:3000
```

---

## 🐳 Run with Docker

```bash
docker-compose up --build
```

This will start:
- Node server
- MongoDB
- Redis

---

## 🔌 Core Socket Events

| Event Name        | Description |
|------------------|------------|
| user:join        | User connected |
| user:leave       | User disconnected |
| message:send     | Send message |
| message:receive  | Receive message |
| typing:start     | Typing started |
| typing:stop      | Typing stopped |

---

## 📊 Scalability Strategy

- Redis Pub/Sub adapter for multi-instance servers
- Stateless JWT authentication
- MongoDB indexing for fast message retrieval
- Decoupled socket event handlers
- Clean layered architecture

---

## 🔐 Authentication Flow

1. User logs in via REST API
2. Server returns JWT token
3. Client attaches token in WebSocket handshake
4. Server verifies token before establishing connection

---

## 🚀 Future Improvements

- Group Chat
- Message Read Receipts
- File Sharing
- Push Notifications
- End-to-End Encryption
- Kubernetes Deployment
- Load Balancing with Nginx

---

## 🎯 What This Project Demonstrates

- Real-time system design
- Event-driven architecture
- WebSocket lifecycle management
- Redis for distributed communication
- Clean full-stack project structuring
- Scalable backend engineering

---

## 👨‍💻 Author

Mohammad Saiful Haque 
GitHub: https://github.com/mohdsaifulhaq18 

---

## 📄 License

This project is licensed under the MIT License.
