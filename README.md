# Smart-Grocery-Application
Smart Grocery is a modern, responsive web application designed to bridge the gap between local farms in Amalner and urban consumers in Nashik. The platform allows users to browse farm-fresh produce, manage a digital cart, and track orders in real-time, while providing administrators with a powerful dashboard for inventory and sales analytics.
# 🍎 Smart Grocery - Full Stack E-Commerce Solution

**Smart Grocery** is a premium, full-stack web application developed to bridge the gap between rural farms in **Amalner** and urban households in **Nashik**. The platform features a high-end "Glassmorphism" UI and a robust backend to handle real-time shopping, order tracking, and administrative analytics.

---

## 🚀 Key Features

### **For Customers**
* **Modern Glassmorphism UI:** A clean, translucent interface built with CSS variables and Poppins typography.
* **Dynamic Shop:** Browse fresh produce with real-time category filtering.
* **Smart Cart & Checkout:** Persistent shopping cart using `localStorage` with automated digital receipt generation.
* **Order Tracking:** Live-style progress stepper to monitor the journey of groceries from "Packing" to "Arrived."
* **Contact Hub:** Integrated messaging system to send inquiries directly to the store admin.

### **For Administrators**
* **Command Center:** A high-level dashboard showing total revenue, order volume, and new customer messages.
* **Sales Analytics:** Interactive data visualization using **Chart.js** showing revenue trends over the last 7 days.
* **Inventory Management:** Full CRUD (Create, Read, Update, Delete) system to manage produce stock and pricing.
* **Message Management:** View and organize customer inquiries sent through the contact form.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Advanced Flexbox/Grid), JavaScript (ES6+) |
| **Backend** | Node.js, Express.js |
| **Database** | MySQL (Relational Schema) |
| **Charts** | Chart.js |
| **Icons** | Font Awesome 6.0 |

---

## 📂 Project Structure

```text
smart-grocery/
├── backend/
│   ├── server.js          # Express API & MySQL Database logic
│   └── package.json       # Backend dependencies
├── frontend/
│   ├── css/
│   │   └── style.css      # Global Theme & Glassmorphism effects
│   ├── js/
│   │   └── ui.js          # Auth logic & Dynamic Header/Footer injection
│   ├── components/        # Reusable HTML snippets (Header, Footer)
│   ├── admin.html         # Admin Command Center
│   ├── admin-analytics.html # Revenue Graphs & Charts
│   ├── contact.html       # Customer Inquiry Page
│   ├── shop.html          # Main Shopping Interface
│   └── index.html         # Homepage
└── database_schema.sql    # MySQL table structures (Users, Orders, Products, Messages)
