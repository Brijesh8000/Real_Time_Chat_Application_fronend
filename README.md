# Real-Time Chat Application – Frontend

A responsive real-time chat application frontend built with **React.js** and **Vite**. It connects to a Spring Boot backend to manage chat rooms through REST APIs and exchange messages in real time using **WebSocket**, **STOMP**, and **SockJS**.

> **Project type:** Frontend application  
> **Status:** Portfolio / learning project

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Backend Integration](#backend-integration)
- [Available Scripts](#available-scripts)
- [Production Build](#production-build)
- [Deployment Notes](#deployment-notes)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

## Overview

The application provides a browser-based interface for users to create or join chat rooms and exchange messages. The frontend uses:

- **REST API requests** for room-related operations.
- **WebSocket messaging** for live communication without refreshing the page.
- **STOMP over SockJS** for messaging destinations and WebSocket connectivity.
- **React Router** for client-side navigation.

The frontend is designed to work with the companion Spring Boot backend and MySQL database.

## Features

- Create chat rooms.
- Join a chat room using its room name.
- Send and receive messages in real time.
- Connect to room-specific message topics.
- Navigate between application pages using React Router.
- Communicate with the backend using REST APIs and WebSocket.
- Configure backend endpoints through Vite environment variables.

> Features such as authentication, file sharing, typing indicators, and video calling should only be listed here once they are implemented in the application.

## Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Component-based user interface |
| Vite | Development server and production build tool |
| JavaScript (ES6+) | Frontend application logic |
| HTML5 | Page structure |
| CSS3 | Styling and responsive layout |
| React Router | Client-side routing |
| REST APIs | Room-related backend communication |
| WebSocket | Real-time, bidirectional communication |
| STOMP | Messaging protocol over WebSocket |
| SockJS | WebSocket connection with fallback support |
| Git and GitHub | Version control and source hosting |

## How It Works

The frontend communicates with the backend using two channels.

### 1. REST API

REST API calls handle room-related operations, such as creating a chat room. The backend exposes the room API under `/api/v1/rooms`.

### 2. WebSocket Messaging

The frontend establishes a connection to the backend WebSocket endpoint and uses STOMP destinations to send and receive messages.

The current messaging configuration is:

| Setting | Value |
|---|---|
| WebSocket endpoint | `/chat` (configurable) |
| STOMP application prefix | `/app` |
| Message destination suffix | `/sendMessage` |
| Room topic prefix | `/topic/room` |

The frontend and backend must use matching endpoint paths and message payload formats for communication to work correctly.

### High-Level Architecture

```text
+-----------------------------+
|       React Frontend        |
|                             |
|  React UI Components        |
|  React Router               |
|  REST API Integration       |
|  STOMP / SockJS Client      |
+--------------+--------------+
               |
       REST API + WebSocket
               |
+--------------v--------------+
|       Spring Boot API       |
|                             |
|  Room REST Controller       |
|  WebSocket / STOMP Handler  |
|  Service Layer              |
|  Spring Data JPA            |
+--------------+--------------+
               |
+--------------v--------------+
|          MySQL              |
+-----------------------------+
```

## Project Structure

The frontend source code is organized into reusable UI components, route-level pages, API/WebSocket services, and global styles. Each component and page has its own JSX file and CSS stylesheet.

```text
src/
├── components/
│   ├── AlertMessage/
│   │   ├── AlertMessage.jsx
│   │   └── AlertMessage.css
│   │
│   ├── Button/
│   │   ├── Button.jsx
│   │   └── Button.css
│   │
│   ├── ChatInput/
│   │   ├── ChatInput.jsx
│   │   └── ChatInput.css
│   │
│   ├── ConnectionStatus/
│   │   ├── ConnectionStatus.jsx
│   │   └── ConnectionStatus.css
│   │
│   ├── FormInput/
│   │   ├── FormInput.jsx
│   │   └── FormInput.css
│   │
│   ├── MessageBubble/
│   │   ├── MessageBubble.jsx
│   │   └── MessageBubble.css
│   │
│   ├── MessageList/
│   │   ├── MessageList.jsx
│   │   └── MessageList.css
│   │
│   └── Navbar/
│       ├── Navbar.jsx
│       └── Navbar.css
│
├── pages/
│   ├── Home/
│   │   ├── Home.jsx
│   │   └── Home.css
│   │
│   ├── CreateRoom/
│   │   ├── CreateRoom.jsx
│   │   └── CreateRoom.css
│   │
│   ├── JoinRoom/
│   │   ├── JoinRoom.jsx
│   │   └── JoinRoom.css
│   │
│   ├── ChatPage/
│   │   ├── ChatPage.jsx
│   │   └── ChatPage.css
│   │
│   └── RoomNotFound/
│       ├── RoomNotFound.jsx
│       └── RoomNotFound.css
│
├── services/
│   ├── roomService.js
│   └── websocketService.js
│
├── styles/
│   └── global.css
│
├── App.jsx
└── main.jsx
```

### Directory Overview

| Directory / File | Responsibility |
|---|---|
| `components/` | Reusable interface components shared across pages. |
| `components/AlertMessage/` | Displays application alerts and feedback messages. |
| `components/Button/` | Provides a reusable button with shared styling. |
| `components/ChatInput/` | Handles composing and submitting chat messages. |
| `components/ConnectionStatus/` | Displays the WebSocket connection state. |
| `components/FormInput/` | Provides reusable form input fields. |
| `components/MessageBubble/` | Renders an individual chat message. |
| `components/MessageList/` | Displays a list of chat messages. |
| `components/Navbar/` | Provides the application's navigation interface. |
| `pages/` | Contains the main route-level screens. |
| `pages/Home/` | Home or landing page. |
| `pages/CreateRoom/` | Screen for creating a chat room. |
| `pages/JoinRoom/` | Screen for joining an existing chat room. |
| `pages/ChatPage/` | Main chat screen for a room conversation. |
| `pages/RoomNotFound/` | Screen displayed when a requested room cannot be found. |
| `services/roomService.js` | Encapsulates room-related REST API operations. |
| `services/websocketService.js` | Encapsulates WebSocket/STOMP connection and messaging logic. |
| `styles/global.css` | Contains global application styles. |
| `App.jsx` | Defines the main application component and route composition. |
| `main.jsx` | Frontend entry point that mounts the React application. |


## Getting Started

Follow these steps to run the frontend locally.

### Prerequisites

Install the following tools:

- [Node.js](https://nodejs.org/) (an active LTS release is recommended)
- npm (included with Node.js)
- [Git](https://git-scm.com/)
- A running instance of the companion Spring Boot backend

### 1. Clone the Repository

Replace the placeholder with the actual frontend repository URL:

```bash
git clone <https://github.com/Brijesh8000/Real_Time_Chat_Application_fronend>
```

### 2. Open the Project Directory

```bash
cd Real_Time_Chat_Application_fronend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root. Start with the example below and adjust the values to match your backend configuration.

```env
# REST API configuration
VITE_ROOM_API_BASE=http://localhost:8081/api/v1/rooms
VITE_CREATE_ROOM_API=http://localhost:8081/api/v1/rooms

# WebSocket configuration
VITE_WS_ENDPOINT=http://localhost:8081/chat
```

The application may also use Vite's development-server proxy, depending on the current `vite.config.js`. If the project uses relative `/api` and `/chat` paths through that proxy, configure the frontend accordingly and set the proxy target to your backend address.

### 5. Start the Development Server

```bash
npm run dev
```

Vite normally starts the application at:

```text
http://localhost:5173
```

Open the address printed in your terminal if Vite selects a different port.

## Environment Variables

| Variable | Purpose | Example |
|---|---|---|
| `VITE_ROOM_API_BASE` | Base URL used for room API requests | `http://localhost:8081/api/v1/rooms` |
| `VITE_CREATE_ROOM_API` | URL used to create a room | `http://localhost:8081/api/v1/rooms` |
| `VITE_WS_ENDPOINT` | Backend WebSocket/SockJS endpoint | `http://localhost:8081/chat` |

**Important:** Vite exposes variables prefixed with `VITE_` to the browser. Do not put passwords, database credentials, private API keys, or other secrets in frontend environment variables. Values embedded in a frontend build are visible to users.

## Backend Integration

The frontend is designed to connect to the companion Spring Boot backend.

### Room API

The backend room API base path is:

```text
/api/v1/rooms
```

The backend's room-creation operation accepts a `roomName` request parameter. Confirm the exact HTTP method and request URL against the controller in the backend repository before documenting additional endpoints.

### WebSocket Destinations

| Destination setting | Configured value |
|---|---|
| SockJS endpoint | `/chat` |
| STOMP application prefix | `/app` |
| Send destination suffix | `/sendMessage` |
| Room topic prefix | `/topic/room` |

The complete send and subscribe destinations are assembled by the frontend using the room name and these configured prefixes. Keep the frontend settings synchronized with the backend WebSocket configuration.

## Available Scripts

The following are common Vite scripts. Check `package.json` for the scripts actually defined in this repository.

| Command | Description |
|---|---|
| `npm install` | Install project dependencies |
| `npm run dev` | Start the local development server |
| `npm run build` | Create an optimized production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run linting, if configured |

## Production Build

Create the production build with:

```bash
npm run build
```

Vite writes the generated static files to the `dist/` directory by default.

To preview the build locally:

```bash
npm run preview
```

## Deployment Notes

The frontend can be hosted on a static hosting platform such as GitHub Pages, Vercel, or Netlify.

Before deploying:

1. Set the production REST API and WebSocket endpoint values.
2. Confirm that the deployed backend is reachable from the browser.
3. Configure backend CORS and WebSocket allowed origins to include the frontend's deployed domain.
4. Ensure the WebSocket endpoint is available over HTTPS/WSS when the frontend uses HTTPS. Browsers generally block insecure mixed-content connections.
5. If deploying to GitHub Pages under a repository subpath, configure Vite's `base` option to match that path and verify React Router's routing strategy.
6. Build the application and deploy the generated `dist/` directory using the hosting provider's instructions.

Do not commit production credentials or private configuration files. Use the hosting provider's environment-variable settings where applicable, keeping in mind that frontend `VITE_` values are public to the browser.

## Troubleshooting

### The frontend cannot connect to the backend

- Confirm that the Spring Boot backend is running.
- Check the REST API and WebSocket endpoint values in `.env` or the Vite proxy configuration.
- Restart the Vite development server after changing environment variables.
- Check the browser console and Network tab for failed requests.

### WebSocket connection fails

- Confirm that the frontend endpoint matches the backend SockJS endpoint.
- Verify that the backend allows the frontend origin.
- Check that the STOMP application prefix, send destination, and topic prefix match the backend configuration.
- For HTTPS deployments, use a secure WebSocket-compatible endpoint.

### Messages are not appearing in a room

- Verify that the frontend subscribes to the correct room topic.
- Verify that the send destination and message payload match the backend message handler.
- Check the backend logs and browser console for connection or messaging errors.

### GitHub Pages displays a blank page or assets return 404

- Check the Vite `base` setting against the repository deployment path.
- Confirm that the deployment workflow publishes the contents of `dist/`.
- Check browser console errors for incorrect asset paths or routing issues.

## Future Enhancements

Possible improvements for future versions include:

- User registration and authentication.
- Private one-to-one conversations.
- Message editing and deletion.
- Typing indicators and online presence.
- Image and file sharing.
- Unread message indicators and notifications.
- Audio and video calling.

## Author

**Brijesh Shaw**  
Java Developer | Spring Boot | React.js | REST APIs | MySQL

- GitHub: [Brijesh8000](https://github.com/Brijesh8000)
- LeetCode: [Brijesh8000](https://leetcode.com/u/Brijesh8000/)

## License

No license has been specified yet. Add a `LICENSE` file and update this section if you decide to distribute the project under an open-source license.
