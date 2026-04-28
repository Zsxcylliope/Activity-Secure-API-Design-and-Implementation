# Secure API Design and Implementation

## Designing and Securing a REST API for a Student Information System

---

## 🛠️ PART A: Access Control Design

### Role Allowed Actions

**Admin**

* Create, read, update and delete (CRUD) all student profiles, grades, and user accounts.
* Assign & manage user roles (Admin, Faculty, Student)
* Reset passwords and manage the login credentials (the password must remain hashed)
* View system reports like logs and performance

**Faculty**

* View student profiles
* Create, update, and submit grades for assigned students/classes only
* View class lists and academic reports of their students
* Cannot delete student records or have access to system settings
* Can update grades only within allowed timeframes
* Cannot view or modify login credentials

**Student**

* View own profile information (e.g., name, course, enrolled subjects)
* View own grades only
* Update limited personal info (email and contact number)
* Can change password
* Cannot modify grades, roles, or system data
* Cannot access admin or faculty endpoints

---

### QUESTIONS

**1. What authorization model did you apply (RBAC, ABAC, etc.)?**
Answer: I applied the RBAC (Role-Based Access Control)

**2. Why is this model appropriate for the system?**
Answer: RBAC is appropriate since the system defines three user roles with no overlapping responsibilities. Each role is assigned only the permissions necessary to perform each user's tasks with the following least privilege, which reduces the risk of unauthorized access or an accidental data modification. It also simplifies management since permissions are assigned to roles instead of individual users. Additionally, the RBAC supports auditability, making it easier to track actions based on roles, which is important for security and compliance in a student information system.

---

## ⚠️ PART B: Security Threat Analysis

| Scenario                        | Threat                                                                                                                                                                                                                                        | Mitigation                                                                                                                                                                                         |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Login API without rate limiting | The system is vulnerable to a brute-force attack, where an attacker repeatedly tries different password combinations until they guess the correct one. This can be done automatically using bots and may lead to unauthorized account access. | Add rate limiting (limit number of login attempts), account lockout after several failed tries, and CAPTCHA to stop automated attacks. Add multi-factor authentication (MFA) for extra protection. |
| API returns all user data       | This can cause a data leak, where users can access sensitive information (like grades or personal data) that they are not supposed to see. It usually happens when there are weak or missing authorization checks.                            | Apply proper authorization so users only see their own data. Return only necessary information (data filtering) and restrict access based on roles (Admin, Faculty, Student).                      |
| HTTP used instead of HTTPS      | Data sent through HTTP is not encrypted, so attackers can intercept it using a Man-in-the-Middle (MITM) attack. This means login credentials and other sensitive data can be stolen or changed.                                               | Use HTTPS with TLS encryption to secure all data in transit. Also, automatically redirect HTTP to HTTPS to ensure safe communication at all times.                                                 |

---

## 🔐 PART C: Encryption Strategy

**1. Which encryption method will you use?**

* Password: Use Hashing
* Stored Grades: Use symmetric encryption
* API Communication: Use HTTPS (TLS encryption)

**2. Justification:**
a. Passwords: Hashing is used because it is one-way, meaning even if the database is leaked, attackers cannot easily recover the original passwords.
b. Stored Grades: Encryption is used because grades need to be readable by authorized users, but still protected from unauthorized access
c. API Communication: HTTPS ensures that data is secure during transmission, preventing attackers from intercepting or modifying sensitive information.

---

## 🔁 PART D: Best Practices Reflection

**Why is security considered a continuous process rather than a one-time implementation?**

Security is considered a continuous process because new threats and vulnerabilities are always being discovered. Even if a system is secure today, it can become outdated as attackers develop new techniques. Regular updates, monitoring, and testing are needed to keep the system protected. Changes in the system, such as adding new features or users, can also introduce new risks. Because of this, security measures must be reviewed and improved over time. It is not enough to set up security once and ignore it. Continuous effort is required to ensure that the system remains safe and reliable.

---

## ✅ Expected Output

* Completed tables
* Written explanations
* Clear security justifications

---

## 📊 Assessment Rubric

| Criteria               | Excellent (5)           | Good (3)       | Needs Improvement (1) |
| ---------------------- | ----------------------- | -------------- | --------------------- |
| Security Understanding | Accurate & deep         | Mostly correct | Weak                  |
| Threat Identification  | Correct & realistic     | Basic          | Incorrect             |
| Encryption Choice      | Appropriate & justified | Partial        | Wrong                 |
| Best Practices         | Well explained          | Limited        | Poor                  |

---

## 🧠 Note

This README directly reflects the completed activity answers and presents them in a clean, structured format for submission or documentation.
