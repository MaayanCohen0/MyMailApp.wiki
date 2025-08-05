# Labels – Email Organization

## Overview

The Label feature enables users to efficiently organize their emails into custom categories. Labels can be assigned to multiple emails simultaneously, allowing for flexible tagging, filtering, and searching. This functionality is fully supported across both the web and Android platforms.

---

## Features

- ✅ Create custom labels with unique names
- ✅ Assign one or more labels to a single email
- ✅ Filter emails by a selected label
- ✅ Edit or delete existing labels
- ✅ Label management synced across all platforms
- ✅ Real-time updates when labeling emails

---

## Platform Availability

### 🖥️ Web Application

- Label list appears in the sidebar under the default folders (Inbox, Spam, etc.)
- Label creation/editing via modal dialog
- Live filter view: clicking a label filters all emails tagged with it
- Real-time synchronization with backend via API

### 📱 Android Application

- Labels are accessible through a dedicated tab or navigation drawer section
- Create and manage labels using the + floating button
- Assign labels to emails from the labels button on each email

---

## Label Workflow

### Step 1: Create a Label

Users can create labels by:

- Clicking "New Label" on the sidebar (Web)
- Tapping the "+" icon in the label tab (Android)

Required fields:

- **Label Name** – Must be unique per user

### Step 2: Assign Labels to Emails

Labels can be applied to emails in the following ways:

- Click "Label" button (Web)
- Click the labels image button on an email (Android)

### Step 3: Filter Emails by Label

Users can click or tap a label to:

- View only the emails tagged with that label

### Step 4: Edit or Delete Labels

- Labels can be renamed or deleted via the label management interface
- Deleting a label does **not** delete the emails, only removes the tag
- Label changes are reflected immediately across all platforms

---

## Input Validation

### Label Name Requirements

- Must be unique per user - no 2 labels with the same name for a single user
- Can contain english letters, numbers

---

## Screenshots

### Web Interface

#### **Web Label Sidebar View - Create/Edit Label Modal**  

<p float="left">
   <img src="https://github.com/user-attachments/assets/63077ade-4a94-4221-869d-2fdb6caababb" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/4b497c73-e5ba-437b-9abc-4139354a32a9" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/e26ef747-cebf-44c7-bda1-bbe3774fc488" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/ecfd02fc-f5f1-4020-b9df-a9de9b6f7349" alt="Screenshot 1" width="300"/>
</p>


#### **Emails Filtered by Label**  

Showing only inbox mails and drafts that are labeled with that specific label. Before and after.
<p float="left">
  <img src="https://github.com/user-attachments/assets/d0130a8a-4e1f-4a2e-9fd2-396846bf6c16" alt="Screenshot 2" width="1000"/>
  <img src="https://github.com/user-attachments/assets/607f7740-83a1-41e5-9d65-964670467c4d" alt="Screenshot 3" width="1000"/>
</p>


### **Android**  

#### **Android Label Sidebar View - Create/Edit Label Modal**  

<p float="left">
   <img src="https://github.com/user-attachments/assets/2b7ce268-6421-4abd-9135-9c8374a545e2" alt="Screenshot 1" width="300"/>
</p>

<p float="left">
   <img src="https://github.com/user-attachments/assets/fda2de37-cd49-49bb-a1a7-8b5f7c0d4e5b" alt="Screenshot 1" width="300"/>
   <img src="https://github.com/user-attachments/assets/fda2de37-cd49-49bb-a1a7-8b5f7c0d4e5b" alt="Screenshot 1" width="300"/>
</p>

#### **Apply Labels to Email - click on the labels button**  

<p float="left">
   <img src="https://github.com/user-attachments/assets/b8470b7d-67d3-4f90-9875-a5ec9233b6b7" alt="Screenshot 1" width="300"/>
</p>

**Create, edit and delete a Label, from the Labels section**  
<p float="left">
  <img src="https://github.com/user-attachments/assets/7d6d1329-90cd-4365-a143-7a541dc0293c" alt="Screenshot 1" width="300" />
</p>
<p float="left">
  <img src="https://github.com/user-attachments/assets/009ee8a9-2046-4543-80a6-65be24e2f1c4" alt="Screenshot 2" width="300" />
  <img src="https://github.com/user-attachments/assets/1fe27347-0063-4a52-b274-3f47788d6fa5" alt="Screenshot 3" width="300" />
</p>


**Emails Filtered by Label - Click the magnifying glass button** 

<p float="left">
  <img src="https://github.com/user-attachments/assets/57f5a07a-2c29-4070-afd6-ef1f387d7152" alt="Screenshot 3" width="300" />
</p>


---

## Error Handling

### Label Already Exists

- **Error:** "Label name already exists"
- **Solution:** Choose a different name

---

## Security & Access

- All label operations require valid JWT token
- Labels are scoped per user – no cross-user access
- Backend enforces input validation and sanitization

---
