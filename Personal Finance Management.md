# Capstone Project Case Study: **Personal Finance Management Tool**

### Duration: 16 hours

### Skill Focus: Full Stack Development + GitHub Copilot

### Project Theme: FinTech, Productivity, Data Visualization

---

## 1. Project Overview

You will build a **Personal Finance Management Tool** that allows users to:

* Track their daily/monthly expenses and income
* Set and monitor budgets
* Get visual insights into their financial behavior

This project balances CRUD operations, user authentication, data visualization, and real-world problem-solving – ideal for applying GitHub Copilot capabilities in a 16-hour window.

---

## 2. Problem Statement

Many individuals struggle to manage their finances due to lack of insight into their spending habits. This tool will allow users to take control of their financial health by visualizing income vs. expenditure trends, managing budgets by categories, and receiving alerts on overspending.

---

## 3. Functional Requirements

### User Features

* **User Registration & Login** (JWT or session-based)
* **Add Expense/Income Entries** (Date, Category, Amount, Note)
* **Create Monthly Budgets** (Category-based budget allocation)
* **Dashboard**:

  * Monthly Spending Summary
  * Budget vs. Actual
  * Pie Chart of Expense Distribution
  * Bar/Line Chart for Spending Trends
* **Transaction History with Filters** (Date, Category, Type)
* **Edit/Delete Transactions**
* **Download Monthly Report (PDF/CSV)**
* **Send report to Email** (Use resend)

---

## 4. Technical Requirements

### Frontend (choose one)

* **React.js** 
* **Angular**

### Backend (choose one)

* **Node.js with Express**
* **ASP.NET Core Web API**

### Database

* MongoDB (if Node.js)
* SQL Server / SQLite / PostgreSQL (if ASP.NET)

### Charts & Visualization

* Chart.js / Recharts / ngx-charts

### PDF/CSV Export

* jsPDF, react-csv, or equivalent

---

## 5. User Roles

* **Regular User** (All users are individual account holders)
* Admin Panel to manage users (stretch feature)

---

## 6. Suggested Architecture

```
Frontend (React/Angular)
    ↕
Backend API (NodeJS/ASP.NET)
    ↕
Database (MongoDB/SQL)
```

* Use **MVC architecture**
* Use **DTOs or Models** to map data
* Use **middleware** for auth
* Use **services** for business logic separation

---

## 7. Wireframe Descriptions

1. **Login/Register Page**
2. **Dashboard Page**

   * Cards for total income, total expense, and savings
   * Pie chart for category-wise expense
   * Bar chart for weekly/monthly spending
3. **Add Transaction Page**
4. **Transactions Table with Filters**
5. **Budget Management Page**
6. **Reports Page (Export Options)**

---