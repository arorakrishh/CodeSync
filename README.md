# CodeSync – Real-Time Collaborative Coding Platform
CodeSync is a powerful real-time collaborative code editor that allows teams to seamlessly code together from anywhere. It's built using **Next.js, Node.js, Socket.IO, and MongoDB**.

[![CodeSync](https://img.shields.io/badge/CodeSync-blue)](https://github.com/arorakrishh/CodeSync)
[![Next.js](https://img.shields.io/badge/Next.js-14.0.4-black)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-blue)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-green)](https://nodejs.org/en)
[![Socket.io](https://img.shields.io/badge/Socket.io-Real--time-orange)](https://socket.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-green)](https://www.mongodb.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)](https://www.typescriptlang.org/)

---



## Table of Contents
1.  [✨ Features](#-features)
*   [🚀 Core Features](#-core-features)
*   [🎯 Advanced Features](#-advanced-features)
*   [🔧 Developer Features](#-developer-features)
2.  [🏗️ Tech Stack](#️-tech-stack)
*   [Frontend](#frontend)
*   [Backend](#backend)
*   [WebSocket Server](#websocket-server)
3.  [📁 Project Structure](#-project-structure)
4.  [⚙️ Environment Setup](#️-environment-setup)
5.  [🛠️ Installation](#️-installation)
6.  [🚀 Running Locally](#-running-locally)
7.  [🔒 Security](#-security)
8.  [🎨 UI Highlights](#-ui-highlights)
9.  [📜 License](#-license)

---



## ✨ Features



### 🚀 Core Features
*   **Real-time Collaboration**: Code together with your team in real-time.
*   **Multi-language Support**: Supports Python, JavaScript, Java, C++, and more.
*   **Instant Code Execution**: Run code and see results immediately.
*   **Live Code Preview**: See changes as they happen.
*   **User Authentication**: Secure signup/login system.
*   **Room-based Collaboration**: Create and join coding spaces.
*   **Active User Tracking**: See who's currently in the room.



### 🎯 Advanced Features
*   **AI Code Completion**: Powered by Mistral AI for intelligent code suggestions.
*   **Real-time Cursor Tracking**: See where other users are typing.
*   **Code Syntax Highlighting**: Beautiful syntax highlighting for all supported languages.
*   **Responsive Design**: Works perfectly on desktop and mobile devices.
*   **Dark/Light Theme**: Toggle between themes for comfortable coding.



### 🔧 Developer Features
*   **WebSocket Communication**: Real-time bidirectional communication.
*   **RESTful API**: Clean and well-documented API endpoints.
*   **MongoDB Integration**: Scalable database solution.
*   **JWT Authentication**: Secure token-based authentication.
*   **Email Notifications**: Welcome emails for new users.

---



## 🏗️ Tech Stack



### Frontend
*   **Framework**: Next.js 14 with React 18
*   **Language**: TypeScript
*   **Styling**: Tailwind CSS with custom components
*   **State Management**: Recoil
*   **Code Editor**: Monaco Editor with AI integration
*   **Real-time**: Socket.IO client
*   **UI Components**: Radix UI primitives with custom styling



### Backend
*   **Runtime**: Node.js with Express
*   **Database**: MongoDB with Mongoose ODM
*   **Authentication**: JWT with bcrypt for password hashing
*   **Real-time**: Socket.IO server
*   **AI Integration**: Mistral AI for code completion
*   **Email Service**: Nodemailer for user notifications



### WebSocket Server
*   Manages **live code synchronization**.
*   Manages **collaboration spaces**.
*   Manages **user presence**.

---



## 📁 Project Structure
```
CodeSync/
├── client/                 # Next.js frontend application
│   ├── app/               # App router pages and components
│   │   ├── auth/          # Authentication pages (login/signup)
│   │   ├── collab/        # Collaboration features
│   │   │   ├── create/    # Create new collaboration
│   │   │   ├── join/      # Join existing collaboration
│   │   │   └── space/     # Main collaboration workspace
│   │   └── states/        # Recoil state management
│   ├── components/        # Reusable UI components
│   │   ├── custom/        # Custom components
│   │   └── ui/           # Radix UI components
│   └── public/           # Static assets
├── server/               # Express.js backend
│   ├── api/             # API routes and models
│   │   ├── models/      # Database models
│   │   ├── user_routes.js
│   │   └── collab_routes.js
│   ├── helper/          # Utility functions
│   └── websocket/       # WebSocket server
└── README.md
```

---



## ⚙️ Environment Setup
Create `.env` files for the `client`, `server`, and `websocket` directories.

#### Client `.env.local`

```env
NEXT_PUBLIC_API_URI=http://localhost:4000
NEXT_PUBLIC_WS_URI=http://localhost:4001
```

#### Server `.env`

```env
PORT=4000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
MISTRAL_API_KEY=your_mistral_api_key
EMAIL_USER=your_email
EMAIL_PASS=your_email_password
```

#### WebSocket Server `.env`

```env
PORT=4001
API_BASE_URL=http://localhost:4000
CORS_ORIGIN=http://localhost:3000
```



### Prerequisites
*   Node.js (v18 or higher)
*   npm, yarn, or pnpm
*   MongoDB Atlas Database
*   Mistral AI API key
*   Git

---



## 🛠️ Installation
1.  Clone the repository:

```bash
git clone https://github.com/arorakrishh/CodeSync.git
cd CodeSync
```

2.  Install client dependencies:

```bash
cd client
yarn install
```

3.  Install server dependencies:

```bash
cd ../server
npm install
```

4.  Install WebSocket server dependencies:

```bash
cd websocket
npm install
```

---



## 🚀 Running Locally
1.  Start the backend server:

```bash
cd server
node --watch server.js
```

2.  Start the WebSocket server:

```bash
cd websocket
node ws-server.js
```

3.  Start the frontend:

```bash
cd client
npm run dev
```

The app will be live at:

*   Frontend: <http://localhost:3000>
*   Backend: <http://localhost:4000>
*   WebSocket: <http://localhost:4001>

---



## 🔒 Security
*   JWT authentication & bcrypt hashing
*   Input validation & sanitization
*   CORS protection
*   Rate limiting

---



## 🎨 UI Highlights
*   Dark/Light theme
*   Monaco editor with syntax highlighting
*   Framer Motion animations
*   Toast notifications & smooth UX

---



## 📜 License
This project is licensed under the MIT License.
You’re free to modify and use it with attribution.

---

Happy Coding with CodeSync! 🚀
