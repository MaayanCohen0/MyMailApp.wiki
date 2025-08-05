# 📨 Spam – Spam Mail Handling Logic

## Overview
The **Spam** screen displays all emails—including messages, drafts, and trash—that contain links found in a shared **blacklist**.  
This collaborative filtering system ensures that suspicious or malicious content is automatically flagged across all user accounts.

## Features
- ✅ Automatically flags emails containing **blacklisted links**
- ✅ Spam detection applies to Inbox, Sent, Drafts, and self-sent messages
- ✅ Users can manually mark emails as spam
- ✅ Marking spam updates the **shared blacklist** for all users
- ✅ Users can **restore** emails mistakenly flagged as spam
- ✅ Restoring removes associated links from the blacklist
- ✅ Cross-platform support (**Web** & **Android**)

## Platform Availability

### 🖥️ Web Application
- Access from the sidebar
- View, preview, or restore spam-marked emails

### 📱 Android Application
- Found in the side drawer
- Spam screen reuses generic email preview view with spam filtering enabled

## Spam Workflow

### Step 1: Automatic Spam Detection
- When an email (including drafts or trash) contains a **blacklisted URL**, it is automatically moved to the **Spam** screen

### Step 2: Manual Spam Marking
- From any screen, users can press **"Mark as Spam"**
In Web press 🚫 button and in Android press <img width="33" height="33" alt="image" src="https://github.com/user-attachments/assets/5b131d8f-47e1-41fa-9012-1aac35af7e7c" /> button

- This:
  - Moves the email to the **Spam** folder
  - Adds **all contained links** to the **shared blacklist**
  - Ensures future messages with the same links are automatically marked as spam

### Step 3: Restore from Spam
- Tap the **↩️\  <img width="35" height="36" alt="image" src="https://github.com/user-attachments/assets/b0fbf70a-eaf1-4a9f-bbcd-c9422aec4008" /> Restore** button on any spam email
- The email is moved back to its **original folder** (Inbox, Sent, Drafts)
- All its links are **removed** from the shared blacklist

## Screenshots

### Web  
#### Spam view and restore option
<p float="left">
  <img src="https://github.com/user-attachments/assets/e324cd5b-5d29-4087-99d6-5263786416d4" alt="Web Spam Light Mode" width="1000"/>
</p>

### Android  
#### Spam screen and restore flow
<p float="left">
  <img src="https://github.com/user-attachments/assets/074d49ca-5563-4e60-9cd3-fe0a2ab2d040" alt="Android Spam Light" width="200"/>
</p>

## Notes
- Spam logic uses a **shared blacklist** visible only to the backend
- Marking spam benefits the **entire user base**
- Users can still recover emails in case of false positives
- Restored emails behave like normal messages (searchable, label-able, etc.)
