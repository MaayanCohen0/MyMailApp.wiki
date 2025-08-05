# 🚀 Running the Application
## Prerequisites

- Docker and Docker Compose (for backend services)
- Node.js and npm (for web development)
- Android Studio and SDK (for Android development)

## Backend Services Setup

To run the backend and frontend services, navigate to the root directory and use Docker Compose:

### 1. Clean up previous containers (if needed):

```bash
docker-compose down
```

### 2. Start all services:

```bash
docker-compose up --build
```

## Web Application Setup

### Open your browser:

```bash
http://localhost:<REACT_APP_FRONTEND_PORT>
```

#### Default:
```bash
http://localhost:3000
```

## Android Application Setup

### 1. Open Android Studio

### 2. Import the Android project:

- File → Open → Select the android app directory - MyEmailApp
- This is important so that Android Studio can recognize it as an Android project.

<img width="672" height="491" alt="image" src="https://github.com/user-attachments/assets/14a08347-81dd-4504-b73c-f3fb29f7a92b" />


- Wait for Gradle sync to complete

### 3. Configure API endpoints:

- Update the API base URL in your Android app configuration
- Ensure it points to your running backend server

### 4. Build and run:

- Connect an Android device or start an emulator
- Click Run or use Ctrl+R

## 🌐 Environment Variables

The system uses environment variables to configure server addresses, ports, security keys, and other settings across all platforms. You can edit them on the .env files.

### 🔁 Backend Environment Variables (./.env)

These are used by the backend servers and infrastructure:

- `FRONTEND_PORT` – Port used by the frontend application
- `BACKEND_PORT` – Port for the backend server
- `SERVER_PORT` – Additional server port (e.g., for the blacklist service)
- `JWT_SECRET` – Secret key used for signing JWT tokens
- `BITS_ARRAY` – Bit array size for the Bloom filter
- `HASH_1`, `HASH_2` – Hash function identifiers for the Bloom filter
- `BLACKLIST_HOST` – Hostname for the blacklist service

### 🌐 Web Frontend Environment Variables (./src/frontend/.env)

These are used by the React frontend application:

- `REACT_APP_WEBSOCKET_URL` – WebSocket URL for communication with the backend
- `REACT_APP_FRONTEND_URL` – Base URL for the frontend interface
- `REACT_APP_BACKEND_URL` – URL of the backend API server
- `REACT_APP_FRONTEND_PORT` / `REACT_APP_BACKEND_PORT` – Ports for the frontend and backend apps

### 📱 Android Configuration

- The Android app configuration uses the port from the .env file.