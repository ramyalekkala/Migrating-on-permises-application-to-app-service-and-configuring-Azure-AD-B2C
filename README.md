# 🚀 Deploying an On-Premises Application to Azure App Service with Azure AD B2C Authentication

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-blue)
![Auth](https://img.shields.io/badge/Auth-Azure%20AD%20B2C-green)
![Deployment](https://img.shields.io/badge/Deployment-Azure%20App%20Service-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Project Overview

This project demonstrates how an **on-premises web application** can be successfully **migrated to the cloud using Azure App Service** and secured with **Azure AD B2C authentication**.

The objective of this implementation was to:

* Move a locally hosted application to the **Azure cloud**
* Implement **secure user authentication**
* Allow **external users to sign up and sign in**
* Improve **security, scalability, and accessibility**

---

## 🧠 Problem Statement

Traditional on-premises applications require manual infrastructure management and lack modern authentication capabilities.

To solve this problem:

* The application was migrated to **Azure App Service**
* Authentication was implemented using **Azure AD B2C**
* Users can now securely access the application using **modern identity management**

---

## 🏗 Architecture

```
User
  │
  ▼
Azure AD B2C Authentication
  │
  ▼
Azure App Service
  │
  ▼
Web Application
```

### Flow Explanation

1. User opens the web application URL.
2. The application redirects the user to **Azure AD B2C login page**.
3. User signs up or signs in.
4. Azure AD B2C verifies the identity.
5. Authentication token is generated.
6. User is redirected back to the application.

---

## 🛠 Technologies Used

| Technology        | Purpose                      |
| ----------------- | ---------------------------- |
| Microsoft Azure   | Cloud platform               |
| Azure App Service | Hosting web application      |
| Azure AD B2C      | Customer identity management |
| App Registration  | Application authentication   |
| User Flows        | Sign-up / Sign-in workflow   |
| GitHub            | Source code management       |

---

## ⚙ Implementation Steps

### 1️⃣ Deploy On-Premises Application to Azure App Service

Steps performed:

* Created **Azure App Service**
* Selected runtime stack
* Configured deployment settings
* Deployed application code
* Verified application access using App Service URL

---

### 2️⃣ Create Azure AD B2C Tenant

Steps:

* Created **Azure AD B2C tenant**
* Linked tenant to Azure subscription
* Switched directory to B2C tenant

---

### 3️⃣ Register the Application

In Azure AD B2C:

* Navigated to **App Registrations**
* Registered the web application
* Configured authentication settings
* Added redirect URI

Example redirect URI used for testing:

```
https://jwt.ms
```

---

### 4️⃣ Create User Flow

Created a **Sign Up and Sign In User Flow**.

Configuration included:

* Email identity provider
* User attributes
* Application claims

Example user flow name:

```
B2C_1_signup_signin
```

---

### 5️⃣ Link Application with User Flow

Steps:

* Selected the registered application
* Linked it with the created user flow
* Executed **Run User Flow** to test authentication

---

### 6️⃣ Test Authentication

Testing process:

1. Open the application URL
2. Redirect to Azure AD B2C login page
3. User signs up or signs in
4. Azure AD B2C validates credentials
5. Token generated
6. Access granted to application

---

## 🔐 Security Benefits

* Secure identity management
* Token-based authentication
* Support for external users
* Multi-factor authentication support
* Centralized identity management

---

## 📊 Key Learnings

Through this project I learned:

* Migrating applications from **on-premises to Azure cloud**
* Configuring **Azure App Service deployment**
* Implementing **Azure AD B2C authentication**
* Managing **identity and access for external users**
* Integrating authentication with cloud applications

---

## 🚀 Future Improvements

Possible enhancements for this project:

* Add **Multi-Factor Authentication (MFA)**
* Integrate **social login providers** (Google, Facebook)
* Implement **CI/CD pipelines**
* Enable **Azure Monitor for logging and monitoring**

---

## 🎯 Conclusion

This project demonstrates how an **on-premises application can be securely migrated to Azure** and enhanced with **modern identity management using Azure AD B2C**.

By leveraging Azure services, applications become:

* More **secure**
* More **scalable**
* Easily **accessible from anywhere**

---

⭐ If you found this project useful, consider giving it a **star** on GitHub!
