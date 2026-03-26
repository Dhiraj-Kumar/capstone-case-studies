# Capstone Project Case Study: **Loyalty Program Management System**

### Duration: 16 hours

### Focus: Full Stack Development + GitHub Copilot

### Project Theme: Customer Engagement, Rewards, CRM

---

## 1. Project Overview

The goal of this project is to develop a **Loyalty Program Management Platform** that allows customers to accumulate points based on purchases or activities, redeem rewards, and track their engagement history.

This is a business-centric application that includes user interaction, reward logic, transactional data, and admin management – making it perfect for demonstrating GitHub Copilot's capabilities in a real-world scenario.

---

## 2. Problem Statement

In today’s competitive market, businesses need to retain customers by rewarding loyalty. This platform will empower businesses to run loyalty programs, while customers can track their points, view eligible rewards, and stay engaged with the brand.

---

## 3. Functional Requirements

### User Features (Customer)

* **User Registration/Login**
* **Dashboard:**

  * View earned points
  * See points history (e.g., purchases, referrals, reviews)
* **Redeem Points for Rewards**
* **View Rewards Catalog**
* **Activity Tracker**
* **Get Email Alerts for Expiring Points or New Rewards**

### Admin Features (Store Admin)

* **Login to Admin Panel**
* **Create & Manage Rewards**

  * Set point requirements
  * Set reward availability status
* **View All Users & Points**
* **Assign Bonus Points (Manually)**
* **Set Point Accumulation Rules**

  * e.g., 1 point per ₹100 spent
* **Export Customer Engagement Report (CSV)**

---

## 4. Technical Requirements

### Frontend (Choose one)

* **React.js** or **Angular**

### Backend (Choose one)

* **Node.js + Express**
* **ASP.NET Core Web API**

### Database

* MongoDB (if Node.js)
* SQL Server / PostgreSQL (if ASP.NET)

### Libraries

* **Chart.js or Recharts** (for activity tracking)
* **CSV export** tools like `react-csv` or `json2csv`

---

## 5. User Roles

* **Customer** – Earns and redeems points
* **Admin** – Manages rewards and users

---

## 6. Suggested Architecture

```
Frontend (React/Angular)
    ↕
Backend API (NodeJS/ASP.NET)
    ↕
Database (MongoDB/SQL)
```

Use proper separation of concerns:

* Routes → Controllers → Services → Repositories/Models

---

## 7. Wireframe Descriptions

### Customer UI

1. **Login/Register**
2. **Points Dashboard**

   * Current balance
   * History table (filter by activity type/date)
   * Chart for engagement trends
3. **Rewards Page**

   * View eligible rewards
   * Redeem button
4. **Activity Page**

   * See how points were earned

### Admin UI

1. **Login**
2. **Rewards Manager**

   * Create/edit/delete rewards
3. **Users & Points Table**
4. **Point Settings Page**
5. **Export Reports Button**