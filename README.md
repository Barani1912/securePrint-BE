# 🛰️ SecurePrint Signaling Server

The SecurePrint Backend is a lightweight, privacy-focused signaling server built with **Express** and **PeerJS Server**. Its primary goal is to act as a broker to introduce two peers (Sender and Receiver) using **WebRTC**, without ever touching or seeing the files themselves.

---

## 🔒 Privacy-First Design

- **Zero Data Handling:** No files are uploaded to this server. It only facilitates the initial "handshake" between browsers.
- **Auto-Expiry:** Inactive connections are automatically purged every **60 seconds** to minimize memory consumption.
- **REST Enforcement:** The server does not allow peers to list or discover other active connections (`allow_discovery: false`).
- **RAM Only:** No database. All routing data is volatile.

---

## 🛠️ Tech Stack

- **Framework:** [Express.js](https://expressjs.com/)
- **P2P Broker:** [PeerJS Server](https://peerjs.com/) (ExpressPeerServer)
- **Node.js**

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Installation
1. Navigate to the backend directory:
   ```bash
   cd securePrint-BE
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

### Running Locally
To start the signaling server:
```bash
npm start
```

The server will run on port `3000` (by default) or the port specified in your environment variables.

---

## 🎯 Endpoints

- **`/peerjs`**: The main entry point for WebRTC peer signaling.
- **`/health`**: Returns the server status. Always reports `"stored": "nothing"` to reinforce its privacy policy.

---

## 🏗️ Technical Configuration
The server uses a custom `ExpressPeerServer` configuration:
- `alive_timeout`: 60000ms (Auto-purge idle sessions)
- `expire_timeout`: 60000ms
- `path`: `/`
- `cors`: Allowed for cross-origin UI access.
