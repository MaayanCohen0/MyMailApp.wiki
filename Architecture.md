# 🏗️ System Architecture

This page provides an overview of the architecture of the multi-platform Gmail-like email application. The system is composed of three main layers: **Frontend (Web & Android)**, **Backend (API Server)**, and **Infrastructure Services** such as a blacklist filter.

---

## 🧱 High-Level Structure

```
[ Web Frontend (React) ]      [ Android App (Native) ]
           |                           |
           +------------+--------------+
                        |
             [ RESTful API Server (Node.js) ]
                        |
            +-----------+------------+
            |                        |
   [ MongoDB Database ]     [ Blacklist Server ]
```

---

## 🌐 Frontend Layer

### 🔹 Web Application (React)
- Built using **React** with **Context API** for state management.
- JWT-based authentication and protected routes.
- Responsive design with support for Dark/Light themes.
- Features include inbox, spam, drafts, labels, user profile, and real-time search.
- Communicates with backend via REST API.

### 🔹 Android Application (Native)
- Native Android app following **Material Design** principles.
- Touch-optimized interface with gesture support and pull-to-refresh.
- Secure token storage and real-time sync with the backend.
- Integrates features like email management, profile viewing, and offline capabilities (if implemented).

---

## 🔧 Backend Layer

### 🛠️ Node.js + Express Server
- REST API developed using **Node.js** and **Express**, following **MVC** architecture.
- Handles authentication, email sending/receiving, drafts, trash, spam, and labels.
- Secured with **JWT middleware** for protected routes.
- Email and user data stored in **MongoDB**.
- Exposes platform-agnostic endpoints used by both web and mobile clients.

---

## 🚫 Blacklist Filter Service

- A dedicated **Blacklist TCP server** checks whether email content contains malicious or blacklisted URLs.
- Implemented with a **Bloom Filter** for efficient URL lookups.
- Supports **concurrent access** with thread-safety mechanisms.
- Integrated with the main API server during email send operations to prevent spam.

---

## 🔐 Authentication Flow

- JWT-based login system.
- Token is issued on successful login and used across all API calls.
- Clients (React & Android) store the token and include it in `Authorization` headers.
- Backend verifies token and grants access accordingly.
- Consistent and secure experience across all platforms.

---

## 🗂️ Database Schema Overview

- **Users**: Credentials, profile info, preferences.
- **Emails**: Sender, recipients, subject, body, timestamps, labels.
- **Drafts**: Partially written emails saved per user.
- **Labels**: Custom tags for email categorization.
- **Blacklist**: URLs marked as spam or harmful.

---

## ⚙️ Infrastructure & Configuration

- Environment variables configure server ports, JWT secrets, and blacklist parameters.
- `.env` files are used across all platforms for consistent setup.
- Docker is used for orchestrating backend and infrastructure services.

---

## 🚀 Scalability & Extensibility

- Modular backend structure (MVC) enables easy feature addition.
- Stateless JWT design ensures scalability for multiple clients.
