# 📚 Library Management System

> A normalised (3NF) relational database system for managing library operations — built with Oracle SQL & PL/SQL, with a fully runnable SQLite simulation in Python.

**Author:** Shreya Mishra | BIT Mesra, Jaipur
**Period:** Mar 2024 – May 2024

---

## ✨ Features

- **3NF schema** with 7 interlinked tables
- **Stored procedures** for issuing and returning books (PL/SQL logic)
- **Business rule enforcement** — 3-book borrowing limit, member suspension check, availability check
- **Automatic fine calculation** — ₹2 per day for late returns
- **Audit logging** — every issue and return is recorded with details
- **Reservations system** — members can reserve unavailable books
- **Analytical queries** — active loans, available inventory, audit trail via Pandas
- **Runs anywhere** — SQLite simulation in Jupyter; Oracle `.sql` script for production use

---

## 📂 Project Structure

```
library-management-system/
│
├── library_management_system.ipynb   # Runnable notebook (SQLite simulation)
├── library_management_system.sql     # Oracle SQL/PL/SQL script (production)
└── README.md
```

---

## 🗃️ Database Schema

```
members ──────────┐
                  ├──► transactions ──► fine_payments
books ────────────┘
  │
  └──► reservations ◄── members
staff ──────────────► transactions
audit_log  (auto-populated on every action)
```

| Table | Description |
|---|---|
| `members` | Library card holders |
| `books` | Catalogue with copy tracking |
| `staff` | Librarians and assistants |
| `transactions` | Issue / return records with due dates |
| `fine_payments` | Fine payment history per transaction |
| `reservations` | Book reservation queue |
| `audit_log` | System-wide action trail |

---

## 🚀 Getting Started

### Option A — SQLite (run anywhere)

**Clone the repo:**
```bash
git clone https://github.com/your-username/library-management-system.git
cd library-management-system
```

**Install dependencies:**
```bash
pip install pandas
```

**Run the notebook:**
```bash
jupyter notebook library_management_system.ipynb
```

### Option B — Oracle SQL (production)

**SQL\*Plus:**
```sql
@library_management_system.sql
```

**SQL Developer:**
Open file → Run Script (`F5`)

---

## ⚙️ Business Rules

| Rule | Detail |
|---|---|
| Borrowing limit | Max 3 books issued per member at a time |
| Lending period | 14 days per book |
| Fine rate | ₹2 per day after due date |
| Suspended members | Cannot borrow until status is cleared |
| Audit trail | All issues and returns auto-logged |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Oracle SQL / PL/SQL | Production database and stored procedures |
| SQLite (Python) | Portable simulation for demonstration |
| Pandas | Analytical query output and reporting |

**Environment:** Python 3.10 · Jupyter Notebook / Google Colab · Oracle SQL Developer

---

## 👩‍💻 Author

**Shreya Mishra** — BIT Mesra, Jaipur

---

## 📄 License

For academic and portfolio purposes.
