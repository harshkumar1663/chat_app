# MERN Chat App

A full-stack messaging app built with React, Express, MongoDB, and Socket.IO. Users can create an account with a profile picture, find other users, send and accept friend requests, and exchange messages in real time. A root view provides basic user account management.

## What it demonstrates

- **Full-stack JavaScript:** React UI backed by an Express API and MongoDB persistence.
- **Real-time messaging:** Socket.IO delivers messages between connected clients; conversations are also stored in MongoDB.
- **Account flows:** Sign-up, sign-in, username availability checks, bcrypt password hashing, and profile picture uploads.
- **Social features:** Search users, manage incoming friend requests, and build a contacts list.
- **Stateful interface:** Redux stores the active username, with separate chat and root-user views.

## Tech stack

| Layer | Tools |
| --- | --- |
| Front end | React 18, Redux, Axios, CSS |
| API and realtime | Node.js, Express, Socket.IO |
| Data | MongoDB, Mongoose |
| Password hashing | bcrypt |

## Run locally

### Requirements

- Node.js and npm
- MongoDB running locally on `127.0.0.1:27017`

The server connects to two local MongoDB databases, `mydata` (accounts) and `User-Data` (profiles, contacts, requests, and chats). MongoDB creates these databases and their collections when data is first written.

### Install dependencies

From the project root:

```bash
npm install
cd server
npm install
cd ..
```

### Start the API and web app

Run each process in a separate terminal from the project root:

```bash
node server/server.js
```

```bash
npm start
```

The React development server runs at [http://localhost:3000](http://localhost:3000). The Express API and Socket.IO server run at `http://localhost:4000`. The client currently uses these local addresses directly.

Create a regular account through the sign-up screen to explore the messaging flow. The root-user credentials are currently hard-coded in `server/server.js`; treat them as development-only and change them before exposing the app to other users.

## How it works

1. The React client sends account, search, and friend-request operations to the Express API.
2. Express stores account records in `mydata` and messaging/social data in `User-Data`.
3. Clients connect to Socket.IO to send message events. The server persists each message to both participants' chat records before broadcasting it to other connected clients.
4. The chat view loads stored conversations through the API, so messages remain available after a client reconnects.

## Project layout

```text
src/
  components/       Sign-in, sign-up, chat, contacts, requests, and root views
  App.js            Application-level view and login state
server/
  server.js         Express API, MongoDB models, and Socket.IO server
  public/           Uploaded profile pictures served by the API
public/             React app static assets
```

## Useful scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the React development server |
| `npm run build` | Create a production build of the React client |
| `npm test` | Run the Create React App test runner |
| `node server/server.js` | Start the Express and Socket.IO server |

## Current scope

This repository is configured for local development: the client and server use fixed localhost URLs, MongoDB connection strings are local, and the root-user credentials are in source. Authentication is implemented as a sign-in flow but does not establish a server-side session or token. Configure secrets, database URLs, deployment origins, and session-based authorization before using this as a production service.
