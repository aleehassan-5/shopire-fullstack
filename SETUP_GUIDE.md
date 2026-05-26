# SHOPIRE Setup Guide

## Step 1: Install and Start XAMPP
1. Download XAMPP: https://www.apachefriends.org/download.html
2. Install it and open XAMPP Control Panel
3. Start both **Apache** and **MySQL**

## Step 2: Create Database
1. Open in browser: http://localhost/phpmyadmin
2. Click "New" on the left side
3. Enter database name: `shopire_db` → click "Create"
4. Click the "Import" tab at the top
5. Use "Choose File" to select `shopire-backend/database.sql`
6. Click "Go" to import

## Step 3: Start Backend
Open a terminal in the `shopire-backend` folder and run:
```
npm install
npm start
```

## Step 4: Open Frontend
Open `shopire-frontend/index.html` in your browser.

## Admin Login
- Email: admin@shopire.com
- Password: admin123
- Admin Panel: shopire-frontend/admin/login.html
