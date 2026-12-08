# Focus Realm

> A real-time collaborative study platform for students and remote teams.

Focus Realm combines public and private study rooms with video calls, chat, screen sharing, Pomodoro timers, task management, background music, and an AI study tutor.

**Live application:** https://focus-realm.onrender.com

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Data Models](#data-models)
- [Real-Time Communication](#real-time-communication)
- [Authentication](#authentication)
- [Environment Variables](#environment-variables)
- [Local Development](#local-development)
- [API Reference](#api-reference)
- [Socket Events](#socket-events)
- [Deployment](#deployment)
- [Interview Deep Dive](#interview-deep-dive)
- [Known Limitations](#known-limitations)
- [Future Improvements](#future-improvements)

---

## Overview

Focus Realm is a full-stack web application designed to make virtual studying feel more collaborative.

Users can:

- Sign in with Google
- Join public study rooms
- Create private rooms
- Invite other users
- Communicate using real-time chat
- Participate in video calls
- Share their screen
- Run synchronized Pomodoro timers
- Collaborate on a persistent task board
- Ask a private AI study tutor questions
- Listen to YouTube music or playlists

The project uses a vanilla JavaScript frontend and an Express.js/Socket.IO backend, with MongoDB for persistence.

---

## Key Features

### Public and Private Rooms

- Three public rooms are automatically seeded in the database.
- Authenticated users can create private rooms.
- Private rooms have an invite code and support a maximum of eight active users.
- Hosts can delete private rooms.
- Each room displays the host and room type.

### Real-Time Video and Audio

- WebRTC provides peer-to-peer media communication.
- Camera and microphone controls are managed independently.
- Microphones are muted by default to protect user privacy.
- Camera-off users display their profile picture.
- Screen sharing is supported in private rooms.
- Google STUN servers provide network connectivity assistance.

### Real-Time Chat

- Messages are persisted in MongoDB.
- The latest 50 messages are loaded when a user joins.
- Users can mention participants with `@username`.
- Mentioning a participant triggers a visual highlight and notification sound.
- Messages beginning with `@bot` can trigger the Groq-powered group assistant.

### Pomodoro and Custom Timers

- Private rooms support configurable focus and break periods.
- Timer state is synchronized across all room participants.
- The server emits timer updates every second.
- A notification sound and toast indicate phase changes.
- Pomodoro timers are cleared when no users remain in the room.

### Agile Task Board

- Tasks support `todo`, `doing`, and `done` states.
- Tasks persist in the room document.
- Users can claim tasks and select a software role.
- Task updates are broadcast to every room participant.

Supported roles include:

- Frontend
- Backend
- Design
- DevOps
- Reviewer

### AI Study Tutor

- Uses Groq's Llama 3.1 model.
- Maintains conversation history locally in the browser.
- Responses are delivered privately to the requesting user.
- The server gracefully disables AI features when `GROQ_API_KEY` is missing.

### Presence and Status

- Tracks online participants per room.
- Supports `online`, `idle`, `DND`, and `ghost` statuses.
- Ghost users remain connected but are hidden from the public participant list.
- Presence is updated after joins, status changes, and disconnects.

### Additional Features

- Light/dark theme support
- Zen mode
- Custom room backgrounds
- YouTube video and playlist player
- Profile drawer
- Mobile-responsive interface
- SEO metadata and structured page titles
- Google Analytics integration
- Render self-ping support

---

## System Architecture

```text
Browser
  |
  |-- HTTP REST API --> Express.js
  |                         |
  |                         |-- MongoDB / Mongoose
  |
  |-- Socket.IO --> Server event handlers
  |                         |
  |                         |-- WebRTC signaling
  |                         |-- Presence state
  |                         |-- Chat and AI messages
  |                         |-- Timers and task updates
  |
  |-- WebRTC --> Peer-to-peer audio/video
```

The browser also connects directly to external services for:

- Google Identity Services
- Google OAuth verification
- YouTube IFrame API
- Groq AI API
- Google STUN servers
- Font and icon CDNs

---

## Technology Stack

### Frontend

- HTML5
- CSS3
- Vanilla JavaScript
- WebRTC
- Socket.IO Client
- Google Identity Services
- YouTube IFrame API
- Font Awesome
- Google Fonts

### Backend

- Node.js
- Express 5
- Socket.IO
- Mongoose
- MongoDB
- JSON Web Tokens
- Google Auth Library
- Groq SDK
- MongoDB Memory Server
- dotenv
- CORS

---

## Project Structure

```text
study-server/
├── backend/
│   ├── models/
│   │   ├── Message.js          # Persistent chat messages
│   │   └── Room.js             # Rooms, invites, and agile tasks
│   ├── db.js                   # MongoDB and memory DB connection
│   ├── server.js               # Express, Socket.IO, and application logic
│   ├── package.json
│   ├── package-lock.json
│   ├── test-groq.js
│   ├── test-groq-models.js
│   └── test-socket.js
├── src/
│   ├── assets/                 # Logos and UI images
│   ├── css/
│   │   └── style.css           # Application styling
│   ├── js/
│   │   ├── auth.js             # Google login flow
│   │   ├── dashboard.js        # Room dashboard and creation
│   │   ├── profile.js
│   │   ├── room.js             # WebRTC, chat, timers, and panels
│   │   └── theme.js
│   ├── pages/
│   │   ├── index.html
│   │   ├── login.html
│   │   ├── dashboard.html
│   │   ├── profile.html
│   │   └── room.html
│   ├── robots.txt
│   └── sitemap.xml
├── public/
│   ├── logo.png
│   └── ring.mp3
├── debug.js
├── test-socket.js
└── README.md
```

---

## Data Models

### Room

```javascript
{
  name: String,
  type: "public" | "private",
  host: String,
  hostName: String,
  hostPicture: String,
  inviteCode: String,
  users: [String],
  tasks: [{
    id: String,
    text: String,
    status: "todo" | "doing" | "done",
    assigneeName: String,
    assigneeRole: String,
    assigneePicture: String
  }],
  createdAt: Date
}
```

### Message

```javascript
{
  roomId: ObjectId,
  user: String,
  message: String,
  createdAt: Date
}
```

---

## Real-Time Communication

### Socket.IO

Socket.IO handles events that require live coordination:

- User presence
- Room joins
- Chat
- AI responses
- Task board updates
- Pomodoro timers
- Custom timer updates
- Host controls
- WebRTC signaling

### WebRTC

WebRTC transports microphone and camera streams directly between clients.

A typical connection flow is:

1. A user joins a Socket.IO room.
2. The client emits `video-ready`.
3. Another user creates a peer connection.
4. An SDP offer is sent over Socket.IO.
5. The remote peer returns an SDP answer.
6. ICE candidates are exchanged.
7. Audio and video streams are established peer-to-peer.

---

## Authentication

Authentication uses Google Identity Services:

1. The browser receives a Google credential.
2. The credential is sent to `POST /auth/google`.
3. The backend verifies it using `GOOGLE_CLIENT_ID`.
4. The server creates a signed JWT.
5. The JWT and user profile are stored in `localStorage`.
6. The JWT authenticates REST and Socket.IO requests.

JWT sessions expire after seven days.

---

## Environment Variables

Create `backend/.env` using the following template:

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/studyhub
JWT_SECRET=replace_with_a_long_random_secret
GOOGLE_CLIENT_ID=your-google-oauth-client-id
GROQ_API_KEY=your-groq-api-key
PORT=5000
RENDER_EXTERNAL_URL=https://your-render-service.onrender.com
```

| Variable | Required | Description |
|---|---:|---|
| `MONGO_URI` | No | MongoDB connection string |
| `JWT_SECRET` | Yes | Signs and verifies JWTs |
| `GOOGLE_CLIENT_ID` | Yes | Google OAuth application client ID |
| `GROQ_API_KEY` | No | Enables AI chat and tutor features |
| `PORT` | No | Server port; defaults to `5000` |
| `RENDER_EXTERNAL_URL` | No | Enables Render keep-alive pings |

If `MONGO_URI` is unavailable, `db.js` attempts to start an in-memory MongoDB server.

---

## Local Development

### Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB instance, or an environment that supports MongoDB Memory Server
- A Google OAuth Web Client ID
- Optional: a Groq API key

### 1. Clone the Repository

```bash
git clone https://github.com/LaveUI/study-server.git
cd study-server
```

### 2. Configure the Backend

```bash
cd backend
cp .env.example .env
```

Update `.env` with your credentials.

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Server

```bash
npm start
```

For automatic restarts during development:

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5000
```

---

## API Reference

### Authentication

#### Verify Google Login

```http
POST /auth/google
Content-Type: application/json
```

```json
{
  "credential": "google-id-token"
}
```

### Rooms

#### Get Public Rooms

```http
GET /rooms
```

#### Get a User's Private Rooms

```http
GET /rooms/my-rooms/:email
```

#### Create a Private Room

```http
POST /rooms
Content-Type: application/json
Authorization: Bearer <jwt>
```

```json
{
  "name": "Exam Preparation",
  "host": "user@example.com",
  "hostName": "User",
  "hostPicture": "https://example.com/avatar.png"
}
```

#### Resolve an Invite Code

```http
GET /rooms/invite/:code
```

#### Delete a Room

```http
DELETE /rooms/:id
Authorization: Bearer <jwt>
```

### Health Check

```http
GET /ping
```

Response:

```text
pong
```

---

## Socket Events

### Client to Server

| Event | Purpose |
|---|---|
| `join-room` | Join a room by MongoDB ID |
| `change-status` | Change presence status |
| `chat-message` | Send and persist a message |
| `ai-private-message` | Ask the private AI tutor |
| `add-agile-task` | Add a persistent task |
| `update-task-status` | Move a task between columns |
| `claim-task` | Assign a user to a task |
| `delete-task` | Remove a task |
| `pomodoro-start` | Start room-wide Pomodoro timers |
| `pomodoro-stop` | Stop a room timer |
| `timer-start` | Start a custom countdown |
| `timer-reset` | Reset a countdown |
| `mute-all` | Let the host mute room participants |
| `video-ready` | Announce WebRTC readiness |
| `video-offer` | Send an SDP offer |
| `video-answer` | Send an SDP answer |
| `ice-candidate` | Exchange ICE networking candidates |

### Server to Client

| Event | Purpose |
|---|---|
| `chat-history` | Send persisted room messages |
| `chat-message` | Broadcast a new message |
| `presence-update` | Broadcast participant presence |
| `room-full` | Reject a room that has reached capacity |
| `room-info` | Send room metadata |
| `agile-tasks-update` | Broadcast task board changes |
| `ai-private-response` | Return an AI tutor response |
| `pomodoro-update` | Broadcast timer state |
| `timer-update` | Broadcast countdown state |
| `video-ready` | Start the WebRTC handshake |
| `video-offer` | Receive an SDP offer |
| `video-answer` | Receive an SDP answer |
| `ice-candidate` | Receive an ICE candidate |
| `force-mute` | Mute all participants |
| `user-disconnected` | Remove a disconnected participant |

---

## Deployment

The project is configured for deployment on platforms such as Render.

Typical deployment configuration:

- Root directory: `backend`
- Build command: `npm install`
- Start command: `npm start`
- Node runtime environment: `18` or newer
- Environment variables: add all required secrets
- MongoDB: use MongoDB Atlas or another hosted database

The Express server serves the frontend directly from `src/`.

Set `RENDER_EXTERNAL_URL` to the public service URL to enable `/ping` keep-alive requests.

---

## Interview Deep Dive

### 1. How does room joining work?

The client reads `roomId` or `invite` from the URL.

- Public and direct room links use `roomId`.
- Shared private links use `invite`.
- The server verifies the room ID and MongoDB document.
- Socket authentication verifies the JWT.
- Private rooms are limited to eight connected sockets.
- The client receives chat history, tasks, and room metadata.

### 2. How is authentication secured?

Google credentials are verified server-side before the server issues a JWT.

The JWT is:

- Signed using `JWT_SECRET`
- Stored in browser `localStorage`
- Sent to Socket.IO as `auth.token`
- Verified for both Socket.IO connections and protected REST operations

A production security improvement would be to move away from `localStorage` and use secure, HTTP-only cookies.

### 3. Why use MongoDB Memory Server?

MongoDB Memory Server provides a fallback database for local development or environments where MongoDB is temporarily unavailable.

It allows the application to start, seed rooms, and test features without a separately installed MongoDB service.

### 4. How does WebRTC differ from Socket.IO?

Socket.IO carries application and signaling events:

- Who is joining?
- What offer or answer is being exchanged?
- What ICE candidate is available?

WebRTC carries the actual media streams:

- Microphone audio
- Camera video
- Screen sharing

Media travels peer-to-peer after the signaling and NAT-traversal process.

### 5. How are presence and timers synchronized?

The server maintains in-memory state for:

- `onlineUsers`
- `timers`
- `pomodoroTimers`
- `roomGoals`

Socket events update this state and broadcast changes to the room.

This is fast and simple, but process-local state does not persist across server restarts or scale horizontally without Redis or another shared store.

### 6. How would you scale the application?

Recommended improvements include:

- Add Redis for Socket.IO horizontal scaling
- Move shared presence and timers into Redis
- Introduce SFU infrastructure for larger video calls
- Add API validation and request schemas
- Add a role/authorization middleware
- Replace large monolithic handlers with controllers and services
- Add automated tests
- Configure structured logging and monitoring
- Move from static HTML to a component framework
- Implement rate limiting
- Secure or rotate OAuth and API secrets

### 7. What are the system's trade-offs?

**In-memory presence**

- Simple and fast
- Lost on server restart
- Not shared between server instances

**Peer-to-peer WebRTC**

- Low server bandwidth
- Direct media exchange
- Peer limits and NAT issues at larger scale

**MongoDB task embedding**

- Tasks are easy to read and update
- The document can become large as features grow
- A separate `Task` collection may become more appropriate later

**Vanilla JavaScript frontend**

- Minimal framework dependencies
- Easy to understand
- State management becomes harder as the codebase grows

---

## Known Limitations

- No formal test suite
- Timer state is in-memory
- Presence state is in-memory
- No Redis adapter for multi-instance Socket.IO
- Private room authorization is limited
- REST routes do not consistently verify JWT ownership
- Chat and AI input are not deeply sanitized
- Video rooms are peer-to-peer and less suitable for very large meetings
- WebRTC currently uses public STUN infrastructure
- `GROQ_API_KEY` is optional, while full AI features require it
- Profile information is partially stored in `localStorage`
- The root package is absent; backend dependencies must be installed inside `backend/`

---

## Future Improvements

- Redis-backed shared state
- TURN server support
- Automated unit and integration tests
- Role-based authorization
- Proper WebSocket reconnection handling
- Message pagination
- Audio/video quality controls
- Push notifications
- Persistent user profiles
- End-to-end chat encryption
- AI moderation and usage limits
- Docker Compose setup
- CI/CD workflows
- TypeScript migration
- React or another modern frontend framework
- Admin dashboard
- Room analytics
- Recording support

---

## License

No license is currently defined. A license must be added before the project is intended for public commercial use.

---

## Author

Built by **LaveUI**.
