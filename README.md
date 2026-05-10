# 💉 TryHackMe – SQL Injection

## 📖 Overview

I recently completed the **SQL Injection** room on TryHackMe.

This room helped me understand one of the most common and dangerous web vulnerabilities used in real-world attacks.

Before learning this, I had heard about SQL Injection many times, but now I finally understand how it actually works behind the scenes.

---

## 🎯 What I Learned

* What SQL Injection (SQLi) is
* How databases interact with web applications
* How attackers bypass login forms
* Why user input validation is important
* Different types of SQL Injection attacks

---

## 🧠 What is SQL Injection?

SQL Injection happens when user input is not properly filtered or sanitized.

Attackers can inject malicious SQL queries into input fields to:

* Bypass authentication
* Access sensitive data
* Modify databases
* Sometimes even gain full control of applications

---

## 🔍 Types of SQL Injection

### ✅ Authentication Bypass

Using SQL queries to log in without valid credentials.

---

### ✅ Union-Based SQL Injection

Used to extract data from databases using the `UNION` statement.

---

### ✅ Error-Based SQL Injection

Uses database error messages to gather information.

---

### ✅ Blind SQL Injection

Attackers extract information indirectly when errors are hidden.

---

## ⚠️ Why SQL Injection is Dangerous

SQL Injection can lead to:

* Data leaks
* Account compromise
* Database exposure
* Full application compromise

This is why secure coding and input validation are extremely important.

---

## 🛡️ Prevention Methods

* Input validation
* Prepared statements
* Parameterized queries
* Limiting database permissions

---

## 🧠 My Experience

This room was honestly very interesting because it showed how small coding mistakes can create huge security risks.

It also helped me understand how web applications communicate with databases.

---

## 📸 Screenshots

<img width="1572" height="827" alt="SQL Injection" src="https://github.com/user-attachments/assets/be683aab-cf93-4295-83e3-ad2b77bb2d6b" />


---

## 👨‍💻 Author

Khizar Nadeem
Cybersecurity Learner 🔐

---

## ⭐ Support

If you found this repository useful, feel free to star ⭐ it.
