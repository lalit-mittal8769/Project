# 🍽️ Restaurant & Stock Management System

An interactive web application built with **Streamlit** that combines front-of-house food ordering with backend inventory tracking and predictive customer spend analytics using Machine Learning.

---

## 📌 Features

### 1. 🍕 Customer Ordering Portal
* **Live Menu Selection:** Order dishes like Butter Chicken & Naan, Margherita Pizza, and Veg Hakka Noodles.
* **Automated Stock Validation:** Verifies real-time ingredient availability before confirming an order.
* **Auto-Debit Ledger:** Automatically logs and deducts ingredient quantities upon successful order placement.

### 2. 🔒 Staff & Inventory Dashboard
* **PIN Authentication:** Secured access for staff members (Default PIN: `1234`).
* **Stock Level Monitoring:** Real-time lookup for ingredient quantities with built-in **Danger Zone warnings** (Stock < 10 units).
* **One-Click Restocking:** Quickly reorder supplies with automated credit transaction logging (+10 units).

### 3. 📊 Predictive Spend Analytics
* **Linear Regression Model:** Analyzes customer dining habits, cuisine preferences, visit frequency, and loyalty status to forecast average spend per visit (`Avg_Spend_Per_Visit_USD`).

---

## 🛠️ Tech Stack

* **Frontend / Framework:** [Streamlit](https://streamlit.io/)
* **Data Processing & Manipulation:** Pandas, NumPy
* **Machine Learning & NLP:** Scikit-Learn, NLTK
* **Data Visualization:** Matplotlib, Seaborn

---

## 📂 Project Structure

```text
├── app.py              # Main Streamlit application
├── proStock.csv        # Inventory transaction ledger
├── proCustom.csv       # Customer demographic & spending dataset
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
