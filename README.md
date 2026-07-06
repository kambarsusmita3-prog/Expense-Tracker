# 💰 Expense Tracker

A full-stack Expense Tracker web application built using **Node.js**, **Express**, **SQLite (better-sqlite3)**, **React**, and **Vite**. The application enables users to record daily expenses, organize them by category, view monthly summaries, filter and paginate expense history, edit existing expenses, and delete unwanted records.

---

## 📌 Features

### Backend
- Express REST API
- SQLite database using better-sqlite3
- Automatic database/table creation
- Add new expenses
- Retrieve expenses with:
  - Pagination
  - Category filtering
  - Month filtering
- Monthly category-wise spending summary
- Update expense details
- Delete expenses
- CORS enabled for frontend communication

### Frontend
- Add new expenses
- Client-side form validation
- Monthly summary visualization
- Category-wise spending bars
- Filter expenses by category
- Paginated expense list
- Delete expenses
- Responsive card-based interface
- Loading indicators
- Error handling

---

# 🛠 Technologies Used

### Backend

- Node.js
- Express.js
- better-sqlite3
- CORS

### Frontend

- React
- Vite
- CSS3

### Database

- SQLite

---

# 📁 Project Structure

```
project/
│
├── backend/
│   ├── index.js
│   ├── package.json
│   └── data.db
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── main.jsx
│   │   └── index.css
│   └── ...
│
└── README.md
```

---

# ⚙️ Installation

## Clone the repository

```bash
git clone <repository-url>
cd project
```

---

## Backend Setup

Open a terminal inside the **backend** folder.

Start the server:

```bash
node index.js
```

Backend runs at:

```
http://localhost:5000
```

---

## Frontend Setup

Open another terminal inside the **frontend** folder.

Run:

```bash
npm run dev
```

The React application will start on Vite's default development server.

---

# 🗄 Database Schema

The application automatically creates the **expenses** table.

| Column | Type | Description |
|---------|------|-------------|
| id | INTEGER | Primary Key |
| title | TEXT | Expense title |
| amount | REAL | Expense amount |
| category | TEXT | Expense category |
| date | TEXT | Expense date (YYYY-MM-DD) |
| created_at | TEXT | Record creation timestamp |

---

# 📂 Expense Categories

- Food
- Transport
- Bills
- Entertainment
- Other

---

# 🌐 REST API Endpoints

## 1. Add Expense

**POST**

```
/expenses
```

Example Request

```json
{
  "title": "Groceries",
  "amount": 850.50,
  "category": "Food",
  "date": "2026-07-06"
}
```

---

## 2. Get Expenses

**GET**

```
/expenses
```

Optional Query Parameters

| Parameter | Description |
|-----------|-------------|
| page | Page number |
| limit | Records per page |
| category | Filter by category |
| month | Filter by month (YYYY-MM) |

Example

```
/expenses?page=1&limit=10&category=Food&month=2026-07
```

---

## 3. Monthly Summary

**GET**

```
/expenses/summary
```

Example

```
/expenses/summary?month=2026-07
```

Sample Response

```json
{
  "month": "2026-07",
  "categories": [
    {
      "category": "Food",
      "total": 2400.50
    },
    {
      "category": "Bills",
      "total": 1800
    }
  ],
  "grandTotal": 4200.50
}
```

---

## 4. Update Expense

**PUT**

```
/expenses/:id
```

Example Request

```json
{
  "amount": 950
}
```

---

## 5. Delete Expense

**DELETE**

```
/expenses/:id
```

---

# 🎨 Frontend Features

### Add Expense

- Title input
- Amount input
- Category dropdown
- Date picker
- Client-side validation

---

### Monthly Summary

- Month selector
- Category-wise expense totals
- Horizontal progress bars
- Grand total display
- Loading state
- Empty-state message

---

### Expense List

- Category filter
- Pagination
- Delete expense
- Formatted currency
- Formatted date
- Loading indicator
- Empty-state message

---

# 📄 Validation Rules

### Backend Validation

- Title is required
- Amount is required
- Category is required
- Date is required
- Amount must be greater than zero

### Frontend Validation

- Title cannot be empty
- Amount must be positive

---

# 📊 Pagination

The API supports pagination using:

```
page
limit
```

Response includes:

- Current page
- Page size
- Total records
- Total pages

---

# 📈 Monthly Summary

The application calculates:

- Total expenses for each category
- Grand total spending
- Relative percentage bars based on the highest category amount

---

# 🚀 Future Enhancements

- Edit expense UI
- Search expenses
- Export expenses to CSV
- Charts using Chart.js
- Budget limits
- Recurring expenses
- Dark mode
- Data export/import

---

# 👨‍💻 Author

Developed as a **Full Stack Expense Tracker** project using **Express**, **SQLite (better-sqlite3)**, **React**, and **Vite** to demonstrate CRUD operations, REST APIs, pagination, filtering, summaries, and frontend-backend integration.
