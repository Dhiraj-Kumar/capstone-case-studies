# Capstone Project Case Study: **Investment Portfolio Tracker**

### Duration: 16 hours
### Project Type: Full Stack Web Application
### Primary Skills: Frontend & Backend Development, API Integration, Data Visualization, GitHub Copilot usage

---

## 1. Project Overview

The objective of this project is to build an **Investment Portfolio Tracker**, a dashboard-based application that enables users to manage and analyze their investments in real-time. It aggregates data from multiple sources, shows portfolio health, and provides visual insights for diversification and trend monitoring.

The project is structured to encourage the use of GitHub Copilot for writing boilerplate code, components, API consumption, data mapping, and chart generation, making it ideal for a 16-hour development sprint.

---

## 2. Problem Statement

Investors often struggle with tracking the performance of their investment portfolios spread across various asset classes and markets. This tool will allow users to aggregate their investments in one place, assess performance against goals, identify market trends, and receive recommendations to optimize their asset allocation.

---

## 3. Functional Requirements

### User Features

* User Registration and Login
* Add, view, update, and delete investment entries

  * Asset name (e.g., Stock/Mutual Fund)
  * Asset type (Equity, Debt, Mutual Fund, Crypto, etc.)
  * Purchase date and amount
  * Quantity / Units
  * Current market value (via real-time/mock data API)
* View portfolio dashboard

  * Total invested vs. current value
  * Gain/loss per asset
  * Diversification breakdown (by asset class)
  * Line chart showing historical performance (mocked or using sample API)
* Portfolio filters: time range, asset class, gainers/losers
* Download portfolio summary as PDF or CSV
* Send portfolio summary as PDF or CSV to email

---

## 4. Technical Requirements

### Frontend (Choose one)

* React.js
* Angular

### Backend (Choose one)

* Node.js + Express
* ASP.NET Core Web API

### Database

* MongoDB (for Node.js projects)
* SQL Server/PostgreSQL (for ASP.NET projects)

### APIs and Libraries

* Market data: Alpha Vantage / Yahoo Finance (or mocked if needed)
* Charting: Chart.js / Recharts / ngx-charts
* PDF/CSV export: jsPDF, react-csv or equivalent

---

## 5. User Roles

* Individual Investor (single user type with full access to portfolio features)

---

## 6. Suggested Architecture

```
Frontend (React/Angular)
  ↕
Backend API (NodeJS/ASP.NET Core)
  ↕
Database (MongoDB or SQL)
```

Ensure proper layering of controllers, services, and repositories.

---

## 7. Wireframe Descriptions

### Dashboard Page

* Cards for total investment, current value, gain/loss
* Pie chart of asset distribution
* Line chart of portfolio value over time
* List of individual assets with filtering and sorting

### Add/Edit Investment Page

* Form for asset details
* Option to fetch current value from API or input manually

### Portfolio History

* Table of all transactions
* Filters for date range, asset type, performance

### Report Download Page

* Button to export current portfolio as PDF/CSV
* Include visual charts in PDF export

---