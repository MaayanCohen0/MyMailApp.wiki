# Android

## Login – User Authentication

### Overview

The login functionality provides secure authentication for users across both web and mobile platforms using **JWT (JSON Web Token)** based authentication. Users can access their email accounts by entering their credentials, which are validated against the backend server.

### Features

- ✅ Secure JWT-based authentication
- ✅ Cross-platform compatibility (Web & Android)
- ✅ Form validation with real-time feedback
- ✅ Remember me functionality
- ✅ Responsive design for all screen sizes
- ✅ Error handling and user feedback

---

### Platform Availability

#### 🖥️ Web Application

- Accessible at `http://localhost:3000/login`
- Responsive design works on desktop, tablet, and mobile browsers

#### 📱 Android Application

- Login screen with Material Design components

---

### Login Process

#### Step 1: Access Login Page From Web

Users can access the login page by:

- Navigating directly to the login URL
- Being redirected when accessing protected routes
- Clicking "Sign In" from the registration page
- Opening the Android App

#### Step 2: Enter Credentials

Users must provide:

- **Username**: Their unique username (alphanumeric characters only)
- **Password**: Their account password (minimum 6 characters)

#### Step 3: Authentication

The system performs the following:

- Validates input format on the client side
- Sends credentials securely to the backend API
- Backend verifies credentials against the database
- Returns JWT token if authentication succeeds
- Stores token locally for subsequent requests

#### Step 4: Access Granted

Upon successful authentication:

- User is redirected to their inbox in Web, and HomePage in Android
- JWT token is stored for automatic authentication

---

### Screenshots

#### Web Interface

- **Web Login Form**  
 <p float="left">
  <img src="https://github.com/user-attachments/assets/780d8404-6d3a-4bb4-be8f-4adcb855308f" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/a2e2b777-68ea-419c-a461-a32c595978ae" alt="Screenshot 2" width="289"/>
</p>

#### Android Interface

- **Android App Login**
 <p float="left">
  <img src="https://github.com/user-attachments/assets/fd4aef09-c143-4225-8272-e73cd8f65571" alt="Screenshot 1" width="300"/>
</p>

---

### Input Validation

#### Username Requirements

- Must contain only alphanumeric characters (A–Z, a–z, 0–9)
- No spaces or special characters allowed
- Case-sensitive matching

#### Password Requirements

- Minimum 6 characters in length
- No spaces allowed
- Can contain letters, numbers, and special characters

#### Real-time Validation

- Input validation occurs as user types
- Visual feedback for invalid inputs
- Clear error messages for validation failures

---

### Error Handling

#### Common Error Scenarios

**Invalid Credentials**

- **Error:** "Invalid username or password"
- **Solution:** Verify username and password are correct
- **Display:** Red error message below form

---

### Security Features

#### JWT Token Management

- Secure token generation and validation
- Automatic token refresh mechanism
- Token expiration handling
- Secure storage (`localStorage` / `SharedPreferences`)
