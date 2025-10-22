# Google OAuth2 Login

A simple implementation of **Google OAuth 2.0** authentication flow using vanilla JavaScript and the **Google Identity Services API**.  
This project demonstrates how to authenticate users with their Google account and obtain their basic profile data and tokens.

---

## 🚀 Features

- Sign in using Google OAuth 2.0
- Fetch user's Google profile information (name, email, picture)
- Retrieve the **Google ID token** and decode it for verification
- Handle token expiration and sign-out events

---

## 🧰 Technologies Used

- **HTML / CSS / JavaScript**
- **Google Identity Services (GIS)** API

---

## ⚙️ Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project and configure **OAuth consent screen**.
3. Under **Credentials**, create a new **OAuth 2.0 Client ID**:
   - Application type: **Web Application**
   - Authorized JavaScript origins:  
     ```
     http://127.0.0.1:5500
     ```
   - Authorized redirect URIs:  
     ```
     http://127.0.0.1:5500/index.html
     ```

4. Copy your **Client ID**.

---