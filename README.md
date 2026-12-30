# Community Library

A small library website built with JSP and MySQL. Visitors can see the books and request to borrow one.

## Pages

| File | What it does |
|---|---|
| `index.html` | Home page |
| `books.jsp` | Lists every book with its status |
| `borrow.html` | Borrow form: name, email, book ID and date |
| `process_borrow.jsp` | Checks that the book is available, marks it as borrowed and records the request |

The MySQL driver and the Apache Commons libraries are included in `WEB-INF/lib`.

## Requirements

- A Java JDK and Apache Tomcat 9 or newer
- MySQL

## Setup

1. Create the database. This schema fits the queries in the JSP files:

   ```sql
   CREATE DATABASE library_db;
   USE library_db;

   CREATE TABLE books (
     BookID INT PRIMARY KEY AUTO_INCREMENT,
     Title  VARCHAR(255) NOT NULL,
     Author VARCHAR(255) NOT NULL,
     Genre  VARCHAR(100),
     Status VARCHAR(20) NOT NULL DEFAULT 'Available'
   );

   CREATE TABLE borrow_requests (
     RequestID   INT PRIMARY KEY AUTO_INCREMENT,
     BookID      INT NOT NULL,
     FullName    VARCHAR(255) NOT NULL,
     Email       VARCHAR(255) NOT NULL,
     BorrowDate  DATE NOT NULL,
     RequestedAt DATETIME NOT NULL,
     FOREIGN KEY (BookID) REFERENCES books (BookID)
   );

   INSERT INTO books (Title, Author, Genre)
   VALUES ('Moby-Dick', 'Herman Melville', 'Fiction');
   ```

2. Set your MySQL username and password near the top of both `books.jsp` and `process_borrow.jsp`.
3. Copy this folder into Tomcat's `webapps` folder as `library`.
4. Start Tomcat and open http://localhost:8080/library/.

## Good to know

This is a learning project. The database login is written in the JSP files, there are no user accounts, and there is no page for returning a book. To return one, set its `Status` back to `Available` in MySQL.

## License

Copyright (c) Swayam Gupta. Source-available and free to use for any purpose. You may change your own copy and send pull requests, but you may not copy the code into another project or use it to build a clone. See [LICENSE](LICENSE) for the full terms.
