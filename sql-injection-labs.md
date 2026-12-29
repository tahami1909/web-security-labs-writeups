# SQL Injection (SQLi) Vulnerability Assessment

**Platform:** PortSwigger Web Security Academy  
**Category:** Server-Side Injection (OWASP Top 10: A03 – Injection)  
**Tools Used:** Web Browser, URL Parameter & Form Manipulation

---

## Lab 1: SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data

### 1. Executive Summary
A **SQL Injection (SQLi)** vulnerability was identified in the product category filter (`?category=`) of the web application. User-supplied input in the HTTP `GET` query parameter is concatenated directly into a backend SQL `WHERE` clause without parameterization, allowing an attacker to bypass the `released = 1` visibility filter and retrieve hidden, unreleased products from the database.

### 2. Vulnerable Backend Logic (Root Cause)
The backend constructs the SQL query dynamically using raw string concatenation:
```sql
SELECT * FROM products WHERE category = 'Corporate gifts' AND released = 1
```
Because single quotes (`'`) are not escaped or parameterized, injecting a closing quote and boolean condition alters the query structure.

### 3. Steps to Reproduce
1. Navigate to the target shopping application and select any product category filter (e.g., **Corporate gifts**), observing the URL parameter `/filter?category=Corporate+gifts`.
2. Append the SQL injection payload `' OR 1=1--` to the `category` parameter in the browser URL bar:
   ```text
   /filter?category=Corporate+gifts' OR 1=1--
   ```
3. Submit the modified `GET` request. The injected `OR 1=1` condition evaluates to `TRUE` for all rows, while `--` comments out `AND released = 1`, exposing all hidden products on the page.

### 4. Proof of Concept (Screenshot)
![SQL Injection Hidden Data Proof](sqli-lab1-hidden-data.png)

### 5. Security Impact
An attacker can bypass application business logic to view confidential, unpublished, or restricted database records. Depending on database permissions, this flaw can be escalated using `UNION` queries to extract sensitive user credentials.

### 6. Remediation
* **Use Parameterized Queries (Prepared Statements):** Separate SQL code from user data so the database treats user input strictly as a literal string value, never as executable SQL commands:
  ```php
  // ✅ Secure Example (PHP PDO)
  $stmt = $pdo->prepare('SELECT * FROM products WHERE category = :category AND released = 1');
  $stmt->execute(['category' => $category]);
  ```
* **Input Allowlisting:** Validate that the `category` parameter matches a strict list of known, permitted category names before querying the database.

---

## Lab 2: SQL Injection Vulnerability Allowing Login Bypass

### 1. Executive Summary
A critical **Authentication Bypass via SQL Injection** vulnerability was identified in the application's login form (`POST /login`). User-supplied input in the `username` field is concatenated directly into the backend SQL authentication query without parameterization. By injecting a closing quote and SQL comment sequence, an attacker can bypass the password verification check entirely and gain full administrative access (`administrator`).

### 2. Vulnerable Backend Logic (Root Cause)
When a user submits credentials, the backend constructs a raw SQL query similar to:
```sql
SELECT * FROM users WHERE username = 'administrator' AND password = 'user_input'
```
Because the `username` parameter is not sanitized or parameterized, injecting `administrator'--` transforms the query into:
```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = '12345'
```
The `--` sequence comments out the `AND password = ...` condition, forcing the database to validate only the username and authenticate the session as `administrator`.

### 3. Steps to Reproduce
1. Navigate to the target application and click **My account** to open the `/login` authentication portal.
2. Enter the following SQL injection payload into the **Username** field:
   ```text
   administrator'--
   ```
3. Enter any arbitrary password (e.g., `12345`) into the **Password** field and click **Log in**.
4. Observe that authentication succeeds without valid credentials, granting full access to the `administrator` account dashboard.

### 4. Proof of Concept (Screenshot)
![SQL Injection Login Bypass Proof](sqli-lab2-login-bypass.png)

### 5. Security Impact
**Critical Severity:** Any unauthenticated attacker can bypass login controls and take over privileged accounts (including `administrator`), leading to full application compromise, unauthorized data modification, and exposure of sensitive user records.

### 6. Remediation
* **Use Parameterized Queries (Prepared Statements):** Bind user inputs as literal parameters so SQL meta-characters (`'`, `--`) cannot alter query logic:
  ```php
  // ✅ Secure Example (PHP PDO)
  \(stmt =\)pdo->prepare('SELECT id, password_hash FROM users WHERE username = :username');
  \(stmt->execute(['username' =>\)username]);
  ```
* **Verify Password Hashes Separately:** Fetch the user record by username first, then verify the submitted password in application code using a strong hashing algorithm (such as `password_verify()` with **bcrypt** or **Argon2**).
* **Implement Multi-Factor Authentication (MFA):** Enforce MFA on administrative accounts to provide defense-in-depth even if primary login logic is compromised.
