# SpendMate 💰

**Live Demo:** https://srinjanighosh.github.io/Spendmate/

SpendMate is a personal finance web application designed to help users track expenses, manage monthly budgets, and understand their spending habits through simple analytics and financial insights.🌐

The project combines expense management, budgeting, payment-method tracking, and visual spending analysis in one responsive web application.

✨ Features

🔐 User Authentication

* Create a SpendMate account
* Secure sign-in and sign-out
* User-specific expense and budget data

💸 Expense Management

* Add new expenses
* Edit existing expenses
* Delete expenses
* Record:

  * Amount
  * Date
  * Category
  * Payment method
  * Description
* View complete expense history

💰 Budget Management

* Set an overall monthly budget
* Set individual category budgets
* Select different months
* Monitor budget usage
* View remaining budget
* Track category-level spending against allocated budgets

💳 Payment Tracking

Separate spending into:

* Cash
* Online

This makes it easier to understand how expenses are being paid.

📊 Analytics

SpendMate provides several spending metrics, including:

* Average spending per day
* Highest-spending category
* Largest individual expense
* Daily spending visualization
* Spending by category
* Monthly spending totals

🔎 Expense Search & Filters

The expense history can be searched and organized using:

* Description/category search
* Category filtering
* Payment-method filtering
* Newest-first sorting
* Oldest-first sorting
* Highest-amount sorting
* Lowest-amount sorting

💡 Personal Finance Insights

SpendMate generates spending insights based on the user's recorded financial activity, including:

* Spending trends
* Spending comparisons
* Budget warnings
* Top spending categories
* Largest expenses
* Cash vs. online spending analysis

📱 Responsive Web Design

The interface is designed to adapt to smaller screens as well as desktop browsers.

🛠️ Tech Stack

* HTML5
* CSS3
* JavaScript
* Supabase

  * Authentication
  * Database
  * User-specific data storage
  SQL for database migration

🏗️ Project Structure

Spendmate/
│
├── index.html
│   └── Main SpendMate web application
│
├── MIGRATION.sql
│   └── Database migration used by the project
│
└── README.md
    └── Project documentation

🔄 How SpendMate Works

The basic workflow is:

```text
User
  ↓
Sign in / Create Account
  ↓
SpendMate Dashboard
  ↓
Set Monthly Budget
  ↓
Add Expenses
  ↓
Expenses Stored in Supabase
  ↓
Analytics & Spending Analysis
  ↓
Financial Insights

The application uses the authenticated user's account to associate financial data with that user.


📊 Example Dashboard

The SpendMate dashboard provides an overview of:

* Monthly budget
* Current-month spending
* Remaining budget
* Cash spending
* Online spending
* Budget usage percentage
* Category budgets
* Daily spending
* Category spending
* Personal finance insights
* Expense history

🗄️ Database
SpendMate uses Supabase as its backend.

The database handles application data such as:

* User profiles
* Categories
* Budgets
* Expenses

The repository also contains `MIGRATION.sql` for the required database migration.

> Note: The Supabase project credentials/configuration used by the application should be handled carefully when deploying or sharing the project.

🚀 Running the Project

1. Clone the repository

   bash
git clone https://github.com/Srinjanighosh/Spendmate.git


2. Open the project

Open the project folder and launch:

index.html

in a modern web browser.

3. Configure Supabase

The application requires the corresponding Supabase project/database configuration and authentication setup.

The database migration included in this repository should be applied to the associated Supabase database where required.

🎯 Project Goals
SpendMate was created to provide a straightforward way to:
* Record everyday expenses
* Maintain monthly spending limits
* Understand spending patterns
* Compare different payment methods
* Monitor category-level budgets
* Make better personal financial decisions using data
  
🔮 Future Scope
Possible future improvements may include additional functionality around the existing web application, while keeping the current core budgeting and expense-management experience.

👩‍💻 Project : SpendMate
Built as a personal finance management web application using **HTML, CSS, JavaScript, and Supabase**.

Repository:
https://github.com/Srinjanighosh/Spendmate

