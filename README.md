# Library Management System

An academic web-based Library Management System developed as part of the Advanced Java Programming course at Eduvos.

## Overview
The application provides user registration and login, a dashboard for viewing books, book borrowing and returning, personal information management, password-reset workflows, and administrator book management.

## Technologies
- Java
- JSP and Java Servlets
- MySQL and JDBC
- REST-style JSON endpoints
- Maven
- Apache Tomcat

## Main features
- User registration, login, logout and password-reset functionality
- Dashboard showing available books
- Borrowing and returning books
- Administrator functionality to add books
- JSON endpoints for user, book and borrowing operations
- Borrowing activity logging

## Project structure
- `src/main/java/` — Java application source code
- `src/main/webapp/` — JSP pages and web resources
- `sql/library_schema.sql` — database schema
- `pom.xml` — Maven configuration

## Setup
1. Create a MySQL database named `librarydb`.
2. Run `sql/library_schema.sql` in MySQL to create the required tables.
3. Configure the database connection using environment variables:
   - `DB_URL` (optional; defaults to the local `librarydb` URL)
   - `DB_USER` (optional; defaults to `root`)
   - `DB_PASSWORD` (set this to your own local MySQL password)
4. Open the project as a Maven project in your IDE.
5. Build the WAR with Maven and deploy it to a compatible Apache Tomcat server.
6. Open the application using the context path configured by your deployment.

## Notes
This repository is an academic portfolio project. Database credentials are not included. Configure your own local credentials before running the application.
