# 🔒 API Security Risk Analysis

## 📌 Project Overview

This project presents a **Security Risk Analysis of a Public API** conducted as part of a cybersecurity internship task.

The goal of this project is to analyze API endpoints, identify potential security vulnerabilities, and suggest remediation strategies — following a **read-only and ethical testing approach**.

---

## 🎯 Objectives

* Analyze public API endpoints
* Identify common API security risks
* Evaluate authentication and authorization mechanisms
* Assess data exposure and response structure
* Suggest real-world remediation techniques

---

## 🌐 API Used

* **API Name:** JSONPlaceholder
* **Base URL:** https://jsonplaceholder.typicode.com
* **Type:** Public Test API

---

## 🛠 Tools Used

* **Postman** – API testing and request analysis
* **Browser Developer Tools** – Header inspection

---

## 🔍 Methodology

1. Reviewed API documentation
2. Tested endpoints using Postman
3. Inspected:

   * Response data
   * Headers
   * Authentication
4. Identified security vulnerabilities
5. Classified risk severity
6. Suggested remediation strategies

---

## 📡 API Endpoints Tested

* `GET /users`
* `GET /posts`
* `GET /comments`
* `GET /users/{id}`

---

## ⚠️ Identified Security Risks

### 🔴 1. Unauthenticated Access

* No authentication required to access endpoints
* **Severity:** High

---


---

### 🟠 2. Excessive Data Exposure

* API returns sensitive user information
* **Severity:** Medium

---

### 🟠 3. No Rate Limiting

* Unlimited requests allowed
* **Severity:** Medium

---

### 🟡 4. Missing Security Headers

* Important security headers not present
* **Severity:** Low–Medium

---

## 💥 Business Impact

* Data breaches and unauthorized access
* Exposure of sensitive user information
* Increased risk of phishing and social engineering
* Potential server overload and downtime
* Weak overall security posture

---

## 🛠 Remediation Recommendations

* Implement authentication (API Keys, OAuth, JWT)
* Apply Role-Based Access Control (RBAC)
* Limit API response data (data minimization)
* Enable rate limiting and throttling
* Add security headers:

  * `X-Frame-Options`
  * `Strict-Transport-Security`
  * `Content-Security-Policy`

---

## 📸 Screenshots

(Add your screenshots here)

* 📷 GET /users response
* 📷 GET /users/{id} comparison
* 📷 Headers inspection
* 📷 Multiple request testing

---

## 📁 Repository Structure

```
API-Security-Risk-Analysis/
│
├── report.pdf
├── screenshots/
│   ├── users.png
│   ├── users_id.png
│   ├── headers.png
│   ├── rate_limit.png
│
└── README.md
```

---

## 📚 References

* https://jsonplaceholder.typicode.com
* https://github.com/OWASP/API-Security
* https://github.com/shieldfy/API-Security-Checklist

---

## 👨‍💻 Author

* **Name:** Arun kumar Morla
* **Role:** Cybersecurity Intern

---

## 🚀 Key Takeaway

This project demonstrates practical skills in:

* API Security Testing
* Risk Identification
* Security Analysis
* Writing Professional Security Reports

---

⚡ *This is a simulated security assessment performed on a public test API for educational purposes only.*
