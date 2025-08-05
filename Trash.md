# 🗑️ Trash – Deleted Emails Management

## Overview
The **Trash** module handles soft-deletion of emails for both Web and Android platforms. When a user deletes an email, it is not permanently removed but moved to the Trash folder, allowing recovery or permanent deletion at a later time.

## Features
- ✅ Trash view with restore and permanent delete options  
- ✅ Automatic purging of old trash items, after 30 days in trash 
- ✅ Cross-platform parity (Web & Android)  
- ✅ Send to spam, Unread \ read toggle, labels editing

## Platform Availability

### 🖥️ Web Application
- Accessible via `/trash` route  
- Trash folder listed in sidebar  
- Click an item to preview, restore, or delete  
- Supports dark/light themes and responsive layout  

### 📱 Android Application
- Accessible from the side navigation drawer  
- Swipe-to-delete and swipe-to-restore supported  
- Uses native Material Design components  

## Trash Workflow

### Step 1: Move to Trash
- Triggered when user taps/clicks **"Delete"** on an email  
- Email is moved to the Trash folder instead of being deleted from the database  

### Step 2: View in Trash
- Users can browse deleted emails via the Trash tab/page  
- Each item displays sender, subject, and a timestamp  

### Step 3: Restore or Delete Permanently
- **Restore**: Moves email back to the Inbox or original folder  
- **Delete Permanently**: Removes the email from the database/storage entirely  
- Confirm dialog shown before permanent deletion  

## Screenshots

## web
### Sending an existing mail to trash-

<p float="left">
  <img src="https://github.com/user-attachments/assets/d32f35cf-e8b5-4b52-86dd-396b4ab89f60" alt="Screenshot 1" width="1000"/>
  <img src="https://github.com/user-attachments/assets/b904e991-d7d1-4bee-a969-75ae77f534c4" alt="Screenshot 1" width="1000"/>
  <img src="https://github.com/user-attachments/assets/7b7e2f05-fd50-4a5f-a7a3-f417ea074945" alt="Screenshot 1" width="1000"/>
  <img src="https://github.com/user-attachments/assets/2e55ed26-207f-466c-abc1-f86ece99cfbf" alt="Screenshot 1" width="1000"/>
</p>


## Android 
#### Notice the green restore button
<p float="left">
  <img src="https://github.com/user-attachments/assets/f074db69-e264-4421-aec1-c172dac43c5d" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/63dfd883-ac4c-42d9-a32b-cf41fdd415f5" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/b889040a-193d-490e-911a-b28e972d3701" alt="Screenshot 1" width="300"/>
</p>



## Notes
- Trash items are auto-deleted after 30 days
- Emails in Trash are excluded from search and starring by default
