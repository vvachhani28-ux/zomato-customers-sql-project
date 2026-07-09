# Zomato Customer Order Analysis — SQL Project

A SQL case-study project modeled on **Zomato**, a food delivery platform, analyzing customer orders, product purchases, and gold membership sign-ups to answer core customer-behavior questions.

## 📌 About

This project builds a small relational database from scratch representing Zomato's order activity: which customers bought what, when, and whether they're a "Gold" (premium) member. It uses SQL joins, aggregation, and subqueries to answer questions about customer spend, visit frequency, product popularity, and gold-member purchase behavior.

## 🗂️ Database Schema

The database `zomatosqlproject` consists of four tables:

| Table | Columns | Description |
|---|---|---|
| `users` | `userid`, `signup_date` | All registered users and the date they signed up |
| `goldusers_signup` | `userid`, `gold_signup_date` | Users who upgraded to Zomato Gold, and when |
| `product` | `product_id`, `product_name`, `price` | The menu items available for purchase |
| `sales` | `userid`, `created_date`, `product_id` | One row per item purchased — who bought what, and when |

**Key relationships:**
- `sales.userid → users.userid`
- `sales.userid → goldusers_signup.userid` (only for Gold members)
- `sales.product_id → product.product_id`

## 🛠️ Tools Used

- **MySQL** — schema creation, seeding, and querying
- **Jupyter Notebook** — documenting the step-by-step query-building process and results
- Core techniques: `INNER JOIN`, `GROUP BY`, aggregate functions, and subqueries

## ❓ Business Questions Answered

1. **What is the total amount each customer has spent on Zomato?**
2. **How many distinct days has each customer placed an order (visited Zomato)?**
3. **What is the most purchased item on the menu, and how many times was it purchased in total — and by which customers?**
4. **Which item did each customer first purchase after becoming a Gold member?**

## 🔍 Approach

1. **Schema setup** — created the four tables (`users`, `goldusers_signup`, `product`, `sales`) and seeded them with sample order data.
2. **Joining sales to product** — used an `INNER JOIN` between `sales` and `product` to attach price information to every purchase, which is the foundation for total-spend calculations.
3. **Aggregation** — used `SUM`, `COUNT`, and `COUNT(DISTINCT ...)` grouped by `userid` or `product_id` to compute total spend, visit frequency, and purchase counts.
4. **Subqueries** — used a subquery to first identify the single most-purchased `product_id`, then reused that result to find which customers bought it.
5. **Joining sales to gold membership** — used an `INNER JOIN` between `sales` and `goldusers_signup` to isolate only the purchases made by Gold members, as a foundation for identifying their first post-signup purchase.

## 📁 Project Structure

```
├── 4-zomato-sql-project-small.ipynb   # Notebook documenting the full step-by-step analysis
├── P-4.txt                            # SQL script — schema creation + all analysis queries
├── README.md                          # Project overview (this file)
└── Project_Report.docx                # Detailed write-up of every topic covered
```

## 🚀 How to Run

1. Run the schema and seed-data script:
   ```sql
   CREATE DATABASE zomatosqlproject;
   USE zomatosqlproject;
   -- then run all CREATE TABLE / INSERT statements from P-4.txt
   ```
2. Run each analysis query from `P-4.txt` in order to answer the four business questions.

## 📊 Key Insights

- Total customer spend is calculated by joining each purchase to its product price and summing per user — a small number of high-value purchases can dominate a customer's total.
- Visit frequency (distinct order days) differs from total item count, since a customer can buy multiple items on the same visit.
- **Product ID 2** is the most purchased item on the menu across all customers.
- Gold membership purchase behavior can be tracked by joining `sales` to `goldusers_signup`, enabling analysis of what members buy first after upgrading — a useful signal for onboarding and retention strategy.

## 📄 License

This project is for educational purposes, using a self-contained fictional dataset built for practicing SQL joins, aggregation, and subquery techniques.
