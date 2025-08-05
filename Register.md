# Registration - User Account Creation

## Overview

The registration functionality allows new users to create accounts for the Gmail-like email application. The system supports comprehensive user profile creation with validation, security measures, and cross-platform compatibility for both web and mobile platforms.

## Features

- ✅ Comprehensive user profile creation
- ✅ Real-time input validation and feedback
- ✅ Profile picture upload support
- ✅ Cross-platform compatibility (Web & Android)
- ✅ Secure data handling and validation
- ✅ Israeli phone number format support
- ✅ Responsive design for all devices

## Platform Availability

### 🖥️ Web Application

- Accessible at `http://localhost:3000/register`
- Full-featured registration form with file upload
- Responsive design for desktop browser

### 📱 Android Application

- Registration screen
- Gallery integration for profile pictures
- Touch-optimized form elements

## Registration Process

### Step 1: Access Registration Form

Users can access registration by:

- Navigating directly to `/register`
- Clicking "Sign Up" or "Create Account" from login page

### Step 2: Complete Required Information

Users must provide all required profile information:

#### Personal Information

- **First Name**: English letters only (A-Z, a-z)
- **Last Name**: English letters only (A-Z, a-z)
- **Birthdate**: Valid past date in YYYY-MM-DD format
- **Gender**: Select from "male", "female", or "other"

#### Account Credentials

- **Username**: Unique alphanumeric identifier
- **Password**: Minimum 6 characters, secure password
- **Phone**: 10-digit Israeli format starting with "05"

#### Optional Information

- **Profile Picture**: Upload image file (.jpg, .jpeg, .png, .gif)

### Step 3: Validation and Verification

The system performs comprehensive validation:

1. Real-time client-side validation as user types
2. Server-side validation for data integrity
3. Username uniqueness verification
4. Phone number format validation
5. Image file validation and processing

### Step 4: Account Creation

Upon successful validation:

1. Account is created in the database
2. Profile picture is processed and stored
3. User receives confirmation
4. Redirect to login page

## Screenshots

### Web Interface

#### Desktop Registration Form

<p float="left">
  <img src="https://github.com/user-attachments/assets/68e87b7a-5f28-4433-8ca3-39363a50696e" alt="Screenshot 3" width="295"/>
  <img src="https://github.com/user-attachments/assets/ab30e5a7-c02a-46a2-9969-5503d21c3e2e" alt="Screenshot 4" width="300"/>
  <img src="https://github.com/user-attachments/assets/b1f95640-4092-4af7-b35a-f758aa0f5826" alt="Screenshot 5" width="305"/>
</p>

#### Mobile Registration

<p float="left">
  <img src="https://github.com/user-attachments/assets/d6108d19-5b22-41da-ab83-0622fc58c8b6" alt="Screenshot 4" width="200"/>
  <img src="https://github.com/user-attachments/assets/daf7e1e2-1786-4d32-90ca-96804cb04df7" alt="Screenshot 4" width="200"/>
  <img src="https://github.com/user-attachments/assets/cc4954b6-f69c-4736-b9dd-7419ff6fd7af" alt="Screenshot 5" width="200"/>
  <img src="https://github.com/user-attachments/assets/6bdb0c94-a6a6-4ad6-b55e-04e74cabaf36" alt="Screenshot 5" width="200"/>
  <img src="https://github.com/user-attachments/assets/a291bbe6-7256-4c65-8d02-6c5ce545344e" alt="Screenshot 5" width="200"/>
</p>


## Field Requirements and Validation

### 👤 First Name

- **Format**: English letters only (A-Z, a-z)
- **Length**: No specific limit, but reasonable length expected
- **Validation**: Real-time check for alphabetic characters only
- **Error Messages**: "First name must contain only English letters"

### 👤 Last Name

- **Format**: English letters only (A-Z, a-z)
- **Length**: No specific limit, but reasonable length expected
- **Validation**: Real-time check for alphabetic characters only
- **Error Messages**: "Last name must contain only English letters"

### 🆔 Username

- **Format**: Alphanumeric characters only (A-Z, a-z, 0-9)
- **Uniqueness**: Must be unique across all users
- **Validation**: Real-time availability checking
- **Error Messages**:
  - "Username must contain only letters and numbers"
  - "Username already exists"

### 🔒 Password

- **Length**: Minimum 6 characters
- **Restrictions**: No spaces allowed
- **Allowed**: Letters, numbers, special characters
- **Validation**: Real-time strength checking
- **Error Messages**:
  - "Password must be at least 6 characters"
  - "Password cannot contain spaces"

### 📱 Phone Number

- **Format**: Exactly 10 digits starting with "05"
- **Pattern**: 05XXXXXXXX (Israeli mobile format)
- **Validation**: Format and length validation
- **Error Messages**: "Phone must be 10 digits starting with 05"

### 📅 Birthdate

- **Format**: YYYY-MM-DD
- **Validation**: Must be a valid past date
- **Restrictions**: Cannot be future date
- **Error Messages**:
  - "Please enter a valid birthdate"
  - "Birthdate cannot be in the future"

### ⚥ Gender

- **Options**: "male", "female", "other"
- **Case**: Case-insensitive
- **Required**: Must select one option
- **Validation**: Must match predefined options

### 🖼️ Profile Picture

- **Formats**: .jpg, .jpeg, .png, .gif
- **Optional**: Not required for registration
- **Size Limits**: Reasonable file size restrictions

## Real-time Validation Features

### Input Feedback

- **Red error messages**: Invalid inputs
- **Loading indicators**: During uniqueness checks

## Error Handling

### Client-Side Errors

#### Validation Errors

- Individual field validation messages
- Form-wide error summary
- Highlighted invalid fields
- Scroll to first error functionality

### Server-Side Errors

#### Duplicate Data

- **Username Exists**: "Username already taken"

#### Validation Failures

- **Invalid Data Format**: Server-side format validation
- **File Processing**: Image upload and processing errors


## File Upload Handling

### Profile Picture Upload

#### Supported Formats

- JPEG (.jpg, .jpeg)
- PNG (.png)
- GIF (.gif)


## Configuration

### Environment Variables

#### Web Frontend (.env)

```
REACT_APP_FRONTEND_PORT=3000
REACT_APP_BACKEND_PORT=8080
```

#### Backend (.env)

```
FRONTEND_PORT=3000
REACT_APP_FRONTEND_PORT=3000
JWT_SECRET=your_secret_key_here
```

#### Android Configuration

- Configure file picker permissions
- Set up camera and gallery access
- Update API endpoints for registration
