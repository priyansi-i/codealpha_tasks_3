# Secure Coding Review Report

## Project Overview
This project reviews a simple PHP login system to identify security
vulnerabilities and implement secure coding practices.

---

## Identified Vulnerabilities

### 1. SQL Injection
**Description:**
User input is directly included in SQL queries, allowing attackers
to manipulate database queries.

**Impact:**
Attackers can bypass authentication or access sensitive data.

---

### 2. Plain Text Password Storage
**Description:**
Passwords are stored and compared as plain text.

**Impact:**
If the database is compromised, all user passwords are exposed.

---

### 3. Use of GET Method
**Description:**
Sensitive credentials are passed through URL parameters.

**Impact:**
Credentials may be logged or cached in browser history.

---

## Remediation Steps

### ✔ Prepared Statements
Used parameterized queries to prevent SQL Injection.

### ✔ Password Hashing
Implemented password hashing using PHP's `password_hash()` and
`password_verify()` functions.

### ✔ Secure Data Transmission
Used POST method to transmit sensitive information.

---

## Best Practices Implemented
- Input validation
- Secure password handling
- Least privilege access
- Error handling improvements

---

## Conclusion
Secure coding practices significantly reduce application vulnerabilities.
Implementing input validation, encryption, and secure authentication
mechanisms is essential for protecting user data.
