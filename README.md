Cross-Site Scripting (XSS) Vulnerability Assessment

Platform: PortSwigger Web Security Academy
Category: Client-Side Web Security (OWASP Top 10: A03 – Injection)
Tools Used: Web Browser, Developer Tools (Inspect Element)

Lab 1: Reflected XSS into HTML Context with Nothing Encoded


1. Executive Summary

A Reflected Cross-Site Scripting (XSS) vulnerability was identified in the blog's search functionality. User-supplied input submitted via the search bar is echoed directly into the HTML response without sanitization or HTML entity encoding, allowing arbitrary JavaScript execution in the victim's browser.

2. Steps to Reproduce

1. Navigate to the target blog application and locate the Search input field.
2. Enter the following proof-of-concept (PoC) payload into the search bar and submit:html
<script>alert(1)</script>
Use code with caution.
3. Observe that the application reflects the raw payload inside the page body, triggering an immediate JavaScript alert(1) popup.

3. Proof of Concept (Screenshot)


4. Security Impact

An attacker can craft a malicious link containing JavaScript and trick a victim into clicking it. Once executed, the script can steal session cookies, capture keystrokes, or perform unauthorized actions on behalf of the victim.

5. Remediation

• Context-Aware Output Encoding: Encode all untrusted user input before rendering it inside HTML (e.g., converting < to &lt; and > to &gt;).
• Content Security Policy (CSP): Implement a strict Content-Security-Policy header (such as script-src 'self') to block inline <script> execution.

Lab 2: Stored XSS into HTML Context with Nothing Encoded


1. Executive Summary

A Stored (Persistent) Cross-Site Scripting (XSS) vulnerability was discovered in the blog's comment section. Malicious JavaScript submitted in the comment field is stored permanently in the backend database and executed automatically inside the browser of every user who views that blog post.

2. Steps to Reproduce

1. Open any blog post on the target application and scroll to the Leave a comment form.
2. Enter the following payload into the Comment field:html
<script>alert(1)</script>
Use code with caution.
3. Fill in valid dummy values for Name and Email, leave Website blank, and click Post Comment.
4. Return to the blog post page; the stored payload executes immediately upon page load, displaying the alert(1) popup.

3. Proof of Concept (Screenshot)


4. Security Impact

Unlike Reflected XSS, Stored XSS requires no phishing link—every visitor or administrator who views the infected post is compromised automatically, creating a high risk of mass account takeover.

5. Remediation

• HTML Output Encoding on Display: Escape special HTML characters (<, >, &, ", ') whenever rendering stored database content back into HTML templates.
• Input Sanitization: If rich text formatting is required, sanitize HTML inputs on the server using a trusted allowlist library (such as DOMPurify).
