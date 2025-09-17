# Live Cursors App

A real-time collaborative web application that displays live user cursors using WebSockets. Built with React (client) and Node.js (server).

## Features

- **Live Cursor Sharing:** See other users' mouse positions in real time.
- **User List:** View connected users and their states.
- **Login:** Choose a username before joining the session.
- **Smooth Cursor Animation:** Uses `perfect-cursors` for fluid cursor movement.

## Project Structure

```
client/   # React frontend (Vite)
server/   # Node.js WebSocket backend
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm

### Setup

#### 1. Install dependencies

```sh
cd server
npm install

cd ../client
npm install
```

#### 2. Start the server

```sh
cd ../server
node index.js
```

#### 3. Start the client

```sh
cd ../client
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## How It Works

- The server ([server/index.js](server/index.js)) manages WebSocket connections and broadcasts user cursor positions.
- The client ([client/src/Home.jsx](client/src/Home.jsx)) connects via WebSocket, sends mouse movements, and renders all active cursors using [`Cursor`](client/src/components/Cursor.jsx).
- Users log in with a username ([client/src/components/Login.jsx](client/src/components/Login.jsx)).

## Tech Stack

- **Frontend:** React, Vite, perfect-cursors, react-use-websocket, lodash.throttle
- **Backend:** Node.js, ws, uuid

## License

MIT
