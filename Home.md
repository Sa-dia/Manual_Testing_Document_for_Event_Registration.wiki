# Test Summary Report – Event Registration System

---

## 1. Purpose
This report summarizes the testing conducted for the **Event Registration System**.  
The primary objective was to ensure the system functions as intended, providing a smooth event registration experience, validating input fields, handling duplicate entries, and ensuring notifications and confirmations work correctly.  
This report focuses on **manual testing** for different features.  

---

## 2. Scope

**In Scope:**
- User registration and login functionality  
- Event registration by users  
- Validation of input fields (emails, dates, mandatory fields)  
- Confirmation emails or messages after registration  
- Duplicate registration handling  

**Out of Scope:**
- Payment gateway integration (if not implemented yet)  
- Admin login and dashboard  

---

## 3. Test Environment

| Environment Component | Details |
|----------------------|---------|
| Operating System      | Windows 10 |
| Browsers              | Chrome 143.0 |
| Devices               | Laptop |
| Database              | Db.sqlite3 |
| Server                | Django Development Server / Node.js (Frontend) |
| Testing Tools         | Manual Testing (no automation tools used) |

---

## 4. Test Case Overview

| TC ID  | Description                           | Status | Tester          | Date        |
|--------|---------------------------------------|--------|----------------|------------|
| TC001  | User can register for an event         | Passed | Sadia Hossain  | 17-Jan-2026 |
| TC002  | System prevents duplicate registration | Passed | Sadia Hossain  | 17-Jan-2026 |
| TC003  | Mandatory fields validation            | Passed | Sadia Hossain  | 17-Jan-2026 |
| TC004  | Password length validation             | Passed | Sadia Hossain  | 17-Jan-2026 |
| TC005  | Valid username checking                | Failed | Sadia Hossain  | 17-Jan-2026 |
| TC006  | Invalid email format shows error       | Passed | Sadia Hossain  | 17-Jan-2026 |
| TC007  | User can login into system             | Passed | Sadia Hossain  | 17-Jan-2026 |
| TC008  | Incorrect password checking            | Passed | Sadia Hossain  | 17-Jan-2026 |
| TC009  | Checking unregistered email            | Passed | Sadia Hossain  | 17-Jan-2026 |
| TC010  | Verify successful payment with valid details | Failed | Sadia Hossain | 17-Jan-2026 |
| TC011  | Verify validation for empty payment fields  | Failed | Sadia Hossain | 17-Jan-2026 |
| TC012  | Verify event list display              | Passed | Sadia Hossain  | 17-Jan-2026 |
| TC013  | Verify admin can login with valid credentials | Failed | Sadia Hossain | 17-Jan-2026 |
| TC014  | Verify all buttons and links are visible and clickable | Passed | Sadia Hossain | 17-Jan-2026 |

---

## 5. Defect Report

| ID       | Description                                       | Severity | Status     | Linked Test Case |
|----------|---------------------------------------------------|----------|-----------|-----------------|
| DEF001   | System allows invalid username registration      | Moderate | Open      | TC005           |
| DEF002   | Cannot verify admin login with valid credentials | Critical | Worked On | TC013           |
| DEF003   | Cannot verify successful payment with valid details | Critical | Worked On | TC011           |

**Defect Trends:**  
- Most issues are related to **admin verification** and **payment validation**.  
- Functional features like **user registration** and **event list view** are stable.  

---

## 6. Test Results Summary
- Total Test Cases: 14  
- Passed: 9  
- Failed: 5  
- Critical Defects: 2  

---

## 7. Conclusion and Recommendations

**Product Readiness:**  
The Event Registration System is **partially ready** for deployment. Core features like event creation, registration, and confirmation emails work as expected. However, critical defects (admin verification and payment verification) must be resolved before production release.  

**Next Steps:**  
1. Fix valid username issue (DEF001)  
2. Implement functional admin verification (DEF002)  
3. Implement functional payment verification (DEF003)  
4. Retest registration flow after bug fixes  
5. Conduct UI responsiveness testing on multiple devices  
6. Consider automated regression tests for future releases  

**Prepared by:** Sadia Hossain  
**Date:** 17-Jan-2026

