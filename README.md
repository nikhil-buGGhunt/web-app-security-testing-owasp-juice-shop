# 🔐 Web Application Security Testing – OWASP Juice Shop

## 📌 Project Overview
This project demonstrates hands-on web application security testing using OWASP Juice Shop. The goal was to identify and exploit vulnerabilities in a controlled environment.

---

## 🎯 Objective
- Perform real-world web security testing  
- Identify vulnerabilities in a web application  
- Understand how attackers exploit input fields  
- Document findings professionally  

---

## 🛠️ Tools & Technologies Used
- Burp Suite (for intercepting HTTP requests)
- OWASP Juice Shop (vulnerable web application)
- Node.js
- Git & GitHub

---

## 🚨 Vulnerability Identified: Cross-Site Scripting (XSS)

### 🔍 Description
Cross-Site Scripting (XSS) is a web vulnerability that allows attackers to inject malicious scripts into web applications. These scripts can execute in the victim's browser.

---

## ⚙️ Steps to Reproduce

1. Open OWASP Juice Shop in browser  
2. Configure Burp Suite proxy (127.0.0.1:8080)  
3. Intercept HTTP request using Burp  
4. Locate input field (search/login)  
5. Inject payload:

```html
<script>alert('XSS')</script>