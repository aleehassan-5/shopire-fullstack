# 🛒 SHOPIRE – Complete E-commerce Project

## ✅ Sirf 4 Steps – Bas Run Karo!

---

## STEP 1: Database Setup (XAMPP)

1. XAMPP kholo → **Apache** aur **MySQL** start karo
2. Browser mein jao: `http://localhost/phpmyadmin`
3. Left side mein **"New"** click karo
4. Database name: `shopire_db` → **Create**
5. `shopire_db` select karo → Upar **"Import"** tab click karo
6. **"Choose File"** → `shopire-backend/database.sql` choose karo → **"Go"**

✅ Database ready!

---

## STEP 2: Backend Chalao

**Command Prompt** kholo aur yeh commands chalao:

```bash
cd shopire-backend
npm install
npm start
```

Browser mein check karo: `http://localhost:5000/api`  
✅ "SHOPIRE Backend chal raha hai!" message aana chahiye

> **Note:** Agar MySQL password set hai, `shopire-backend/.env` file mein `DB_PASSWORD=apna_password` set karo

---

## STEP 3: Frontend Chalao

Option A – **VS Code Live Server** (recommended):
- VS Code install karo
- Extension install karo: "Live Server"  
- `shopire-frontend` folder VS Code mein kholo
- `index.html` par right-click → **"Open with Live Server"**

Option B – **XAMPP se:**
- `shopire-frontend` folder copy karo `C:\xampp\htdocs\shopire\` mein
- Browser mein: `http://localhost/shopire/`

---

## STEP 4: Test Karo!

| Feature | URL |
|---------|-----|
| 🏠 Homepage | `index.html` |
| 🔐 Login/Signup | `login.html` |
| 🛒 Cart | `cart.html` |
| 💳 Checkout | `checkout.html` |
| 📦 Meri Orders | `orders.html` |
| 🏪 Shop | `shop.html` |

### Admin Login:
- Email: `admin@shopire.com`
- Password: `admin123`

---

## 📁 Folder Structure

```
shopire-backend/
├── server.js          ← Main server
├── package.json
├── .env               ← DB config (password yahan daalo)
├── database.sql       ← Database setup
├── config/db.js
├── middleware/auth.js
└── routes/
    ├── auth.js
    ├── products.js
    ├── cart.js
    └── orders.js

shopire-frontend/
├── index.html         ← Homepage
├── login.html         ← Login/Signup ✨
├── cart.html          ← Cart (backend se connected)
├── checkout.html      ← Order place karo ✨
├── orders.html        ← Apni orders ✨
├── shop.html
├── product-detail.html
├── blog.html
├── contact.html
├── category-*.html    ← Sab category pages
└── js/
    ├── api.js         ← Backend se connect karta hai
    └── shopire-nav.js ← Navigation (login/logout support)
```

---

## 🔧 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/signup | Account banao |
| POST | /api/auth/login | Login karo |
| GET | /api/products | Sab products |
| GET | /api/cart | Cart dekho |
| POST | /api/cart/add | Cart mein add karo |
| POST | /api/orders/place | Order place karo |
| GET | /api/orders/my | Apni orders |

---

## ❓ Common Issues

**Backend start nahi ho raha?**
→ XAMPP mein MySQL running hai check karo
→ `.env` mein DB_PASSWORD sahi likha hai?

**Frontend kaam nahi kar raha?**
→ Backend pehle start karo (`npm start`)
→ Browser console mein errors dekho (F12)

**CORS error aa raha hai?**
→ Backend server `localhost:5000` par chal raha hai check karo
