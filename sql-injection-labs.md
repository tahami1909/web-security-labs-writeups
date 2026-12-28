SQL Injection (SQLi) Vulnerability Assessment

Platform: PortSwigger Web Security Academy
Category: Server-Side Injection (OWASP Top 10: A03 – Injection)
Tools Used: Web Browser, URL Parameter Manipulation

Lab 1: SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data


1. Executive Summary

A SQL Injection (SQLi) vulnerability was identified in the product category filter (?category=) of the web application. User-supplied input in the HTTP GET query parameter is concatenated directly into a backend SQL WHERE clause without parameterization, allowing an attacker to bypass the released = 1 visibility filter and retrieve hidden, unreleased products from the database.

2. Vulnerable Backend Logic (Root Cause)

The backend constructs the SQL query dynamically using raw string concatenation:
sql
SELECT * FROM products WHERE category = 'Corporate gifts' AND released = 1
Use code with caution.
Because single quotes (') are not escaped or parameterized, injecting a closing quote and boolean condition alters the query structure.

3. Steps to Reproduce

1. Navigate to the target shopping application and select any product category filter (e.g., Corporate gifts), observing the URL parameter /filter?category=Corporate+gifts.
2. Append the SQL injection payload ' OR 1=1-- to the category parameter in the browser URL bar:text
/filter?category=Corporate+gifts' OR 1=1--
Use code with caution.
3. Submit the modified GET request. The injected OR 1=1 condition evaluates to TRUE for all rows, while -- comments out AND released = 1, exposing all hidden products on the page.

4. Proof of Concept (Screenshot)


5. Security Impact

An attacker can bypass application business logic to view confidential, unpublished, or restricted database records. Depending on database permissions, this flaw can be escalated using UNION queries to extract sensitive user credentials.

6. Remediation

• Use Parameterized Queries (Prepared Statements): Separate SQL code from user data so the database treats user input strictly as a literal string value, never as executable SQL commands:php
// ✅ Secure Example (PHP PDO)
$stmt = $pdo->prepare('SELECT * FROM products WHERE category = :category AND released = 1');
$stmt->execute(['category' => $category]);
Use code with caution.
• Input Allowlisting: Validate that the category parameter matches a strict list of known, permitted category names before querying the database.
