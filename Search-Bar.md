# 🔍 Search Bar - Mail Search Functionality

## Overview

The search bar provides a fast and intuitive way to locate emails using keyword-based, case-insensitive search.  
Users can search emails in **Drafts**, **Sent**, and **Incoming** folders by typing any part of the subject, sender, recipient, or body content.  
Search supports live suggestions and history tracking to enhance usability.

## Features

- ✅ Real-time filtering as user types
- ✅ Case-insensitive substring search
- ✅ Works on Drafts, Sent, and Incoming mails
- ✅ Matches subject, sender, recipients, and content
- ✅ Recent search history (up to 6 items)
- ✅ Live suggestions with clickable previews
- ✅ Ability to remove specific search terms from history
- ✅ "Clear History" button for full deletion
- ✅ Search result opens full email instantly

## Platform Availability

### 🖥️ Web Application

- Search bar appears in the main interface
- Live suggestions show dynamically as user types
- Mouse hover or click on search bar reveals recent search terms
- Users can delete individual items or clear full search history

### 📱 Android Application

- Search icon available in top app bar
- Opens full-screen search UI
- Real-time filtered list as the user types
- Supports clickable suggestions from local history

## Search Workflow

### Step 1: Open the Search Bar

- **Web**: Click the search input or focus using keyboard
- **Android**: Tap the search icon in the top bar

### Step 2: Type Your Search Term

- Case-insensitive substring match on:
  - 📬 Subject
  - 👤 Sender
  - 👥 Recipient
  - 📝 Body
- Matching emails are shown dynamically

### Step 3: View and Use Suggestions

- Suggestions appear below the search bar:
  - Recent searches from local history
  - Live matching emails with subject and sender
- Tap on:
  - 🕘 Recent search term → triggers new search
  - 📧 Email suggestion → opens full email view

### Step 4: Manage Search History (only in Web)

- ❌ Click "x" to remove specific search term
- 🗑️ Click "Clear History" to delete all saved terms
- History updates immediately after any change

### Step 5: Full Search Execution

- Press `Enter` to show all search results
- If no results are found, a clear message is shown

## Screenshots

### Web Interface

#### Mail Search Bar with Results

<p float="left">
<img width="596" alt="image" src="https://github.com/user-attachments/assets/923b8efb-143a-445f-82fc-2228141d0e54" />

<img width="1910"  alt="image" src="https://github.com/user-attachments/assets/02439782-51a8-4481-a278-9e1d31cb8e8b" />
<img width="1575" alt="image" src="https://github.com/user-attachments/assets/199e0310-2798-4b64-8b76-eba347b61844" />
<img width="706" alt="image" src="https://github.com/user-attachments/assets/0852f852-2ee8-486a-9aa9-e98c021d37c4" />


</p>

### Android Interface

#### Mobile Search Experience

<p float="left">
<img width="331" alt="image" src="https://github.com/user-attachments/assets/c6f4fbdf-0192-4cda-ae3a-b459fd8b0d90" />




<img width="200" alt="image" src="https://github.com/user-attachments/assets/df640ac6-bf0d-4913-a8f5-2eb594d35ba6" />




<img width="200" alt="image" src="https://github.com/user-attachments/assets/53576033-0d72-46be-9332-6818987fad3f" />

</p>

## Notes

- Search history is stored locally (per device)
- Search does **not** require pressing Enter to show suggestions
- Full search result appears only after pressing Enter


