# OLMS Project Documentation

## 1. ER Diagram

The system is centered on these entities:
- User
  - user_id
  - username
  - password
  - role
- Book
  - book_id
  - title
  - author
  - status
- IssueRecord
  - issue_id
  - book_id
  - user_id
  - issue_date
  - return_date
  - fine

### ER Relationship Summary
- One User can issue many Books.
- One Book can be issued in many IssueRecord entries over time.
- Each IssueRecord belongs to one User and one Book.

## 2. DB Code

```sql
CREATE TABLE users (
  user_id INT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(50) NOT NULL UNIQUE,
  password VARCHAR(100) NOT NULL,
  role VARCHAR(20) DEFAULT 'student'
);

CREATE TABLE books (
  book_id INT PRIMARY KEY AUTO_INCREMENT,
  title VARCHAR(100) NOT NULL,
  author VARCHAR(100) NOT NULL,
  status VARCHAR(20) DEFAULT 'Available'
);

CREATE TABLE issue_records (
  issue_id INT PRIMARY KEY AUTO_INCREMENT,
  book_id INT NOT NULL,
  user_id INT NOT NULL,
  issue_date DATE NOT NULL,
  return_date DATE NULL,
  fine DECIMAL(10,2) DEFAULT 0.00,
  FOREIGN KEY (book_id) REFERENCES books(book_id),
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

## 3. Architecture Diagram

```text
Client Browser
  └── Frontend (HTML/CSS/JavaScript)
        └── Express Backend (Node.js)
              ├── Login API
              ├── Books API
              └── Dashboard API
```

## 4. Complete Source Code

Frontend files:
- frontend/index.html
- frontend/login.html
- frontend/dashboard.html
- frontend/books.html
- frontend/css/style.css
- frontend/js/script.js

Backend files:
- backend/server.js
- backend/package.json
- backend/test/server.test.js

## Output Explanation

This project is a simple Online Library Management System prototype that allows users to:
- view the home page,
- log in with basic credentials,
- view available books,
- view the dashboard services.

The frontend is built using HTML, CSS, and JavaScript, while the backend uses Node.js with Express. The current version uses in-memory data for demonstration purposes and is ready for future database integration.
