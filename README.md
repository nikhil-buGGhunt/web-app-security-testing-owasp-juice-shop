# Web Application Security Testing using OWASP Juice Shop

## 📌 Overview
This project demonstrates practical web application security testing by identifying a DOM-based Cross-Site Scripting (XSS) vulnerability in OWASP Juice Shop.

## 🧪 Vulnerability Type
- DOM-Based Cross-Site Scripting (XSS)

## ⚙️ Tools Used
- Burp Suite
- OWASP Juice Shop
- Web Browser (Firefox/Chrome)

## 🚀 Steps to Reproduce

1. Run the OWASP Juice Shop application locally
2. Open the following URL in browser:

http://127.0.0.1:3000/#/search?q=<iframe src="javascript:alert(1)">

3. Observe that a JavaScript alert popup is triggered

## 📸 Proof of Concept

### Payload Injection
![Payload](screenshots/payload.png)

### XSS Execution (Popup)
![Popup](screenshots/popup.png)

## 🎯 Impact
- Execution of arbitrary JavaScript in victim's browser
- Potential session hijacking
- Sensitive data exposure

## 🛡️ Mitigation
- Proper input validation and sanitization
- Output encoding
- Secure DOM handling

## 📚 Learning Outcome
- Understanding of DOM-based XSS
- Hands-on experience with Burp Suite
- Practical exposure to web application vulnerabilities 
