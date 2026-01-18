# # 📝 Test Summary Report – Event Registration System

---

## 🎯 1. Purpose
This report summarizes the testing conducted for the **Event Registration System**.  
The primary objective was to ensure the system functions as intended, providing a smooth event registration experience, validating input fields, handling duplicate entries, and ensuring notifications and confirmations work correctly.  
This report focuses on **manual testing** for different features.  

---

## 🔍 2. Scope

**✅ In Scope:**
- User registration and login functionality  
- Event registration by users  
- Validation of input fields (emails, dates, mandatory fields)  
- Confirmation emails or messages after registration  
- Duplicate registration handling  

**❌ Out of Scope:**
- Payment gateway integration (if not implemented yet)  
- Admin login and dashboard  

---

## 💻 3. Test Environment

<img width="721" height="266" alt="Test Environment" src="https://github.com/user-attachments/assets/63624c3f-20db-4c8d-837f-bc43337d41f4" />

---

## 🧪 4. Test Case Overview

| TC ID  | Description                           | Status | Tester          | Date        |
|--------|---------------------------------------|--------|----------------|------------|
| TC001  | User can register for an event         | ✅ Passed | Sadia Hossain  | 17-Jan-2026 |
| TC002  | System prevents duplicate registration | ✅ Passed | Sadia Hossain  | 17-Jan-2026 |
| TC003  | Mandatory fields validation            | ✅ Passed | Sadia Hossain  | 17-Jan-2026 |
| TC004  | Password length validation             | ✅ Passed | Sadia Hossain  | 17-Jan-2026 |
| TC005  | Valid username checking                | ❌ Failed | Sadia Hossain  | 17-Jan-2026 |
| TC006  | Invalid email format shows error       | ✅ Passed | Sadia Hossain  | 17-Jan-2026 |
| TC007  | User can login into system             | ✅ Passed | Sadia Hossain  | 17-Jan-2026 |
| TC008  | Incorrect password checking            | ✅ Passed | Sadia Hossain  | 17-Jan-2026 |
| TC009  | Checking unregistered email            | ✅ Passed | Sadia Hossain  | 17-Jan-2026 |
| TC010  | Verify successful payment with valid details | ❌ Failed | Sadia Hossain | 17-Jan-2026 |
| TC011  | Verify validation for empty payment fields  | ❌ Failed | Sadia Hossain | 17-Jan-2026 |
| TC012  | Verify event list display              | ✅ Passed | Sadia Hossain  | 17-Jan-2026 |
| TC013  | Verify admin can login with valid credentials | ❌ Failed | Sadia Hossain | 17-Jan-2026 |
| TC014  | Verify all buttons and links are visible and clickable | ✅ Passed | Sadia Hossain | 17-Jan-2026 |

---

## 🐞 5. Defect Report

<img width="788" height="297" alt="Defect Report" src="https://github.com/user-attachments/assets/ee92e289-4184-463e-b182-38c99d914b90" />

**Defect Trends:**  
- Most issues are related to **admin verification** and **payment validation**.  
- Functional features like **user registration** and **event list view** are stable.  

---

## 📊 6. Test Results Summary

<img width="721" height="455" alt="Test Results Summary" src="https://github.com/user-attachments/assets/6efe5a24-81aa-4664-bbab-4261005cbb45" />

---

## ✅ 7. Conclusion and Recommendations

**Product Readiness:**  
The Event Registration System is **partially ready** for deployment. Core features like event creation, registration, and confirmation emails work as expected. However, **critical defects** (admin verification and payment verification) must be resolved before production release.  

**Next Steps:**  
1. ⚡ Fix valid username issue (**DEF001**)  
2. ⚡ Implement functional admin verification (**DEF002**)  
3. ⚡ Implement functional payment verification (**DEF003**)  
4. 🔄 Retest registration flow after bug fixes  
5. 📱 Conduct UI responsiveness testing on multiple devices  
6. 🤖 Consider automated regression tests for future releases  

**Prepared by:** Sadia Hossain  
**Date:** 17-Jan-2026
