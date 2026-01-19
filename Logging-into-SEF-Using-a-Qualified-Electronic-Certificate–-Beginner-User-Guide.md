# Logging into SEF Using a Qualified Electronic Certificate

**Document Type:** User-Focused Technical Guide  
**Domain:** Serbian Electronic Invoice System (SEF)  
**Geographical Scope:** Serbia  
**Format:** Markdown  
**Audience:** Beginner Users  
**Status:** Portfolio Sample  
## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Login Procedure Using a Qualified Electronic Certificate](#login-procedure-using-a-qualified-electronic-certificate)
   - [Step 1 – Access the SEF Portal](#step-1--access-the-sef-portal)
   - [Step 2 – Redirect to the Electronic Identification Portal](#step-2--redirect-to-the-electronic-identification-portal)
   - [Step 3 – Select Certificate-Based Login](#step-3--select-certificate-based-login)
   - [Step 4 – Enter Certificate PIN](#step-4--enter-certificate-pin)
   - [Step 5 – Successful Authentication and Access](#step-5--successful-authentication-and-sef-access)
4. [Troubleshooting Login Errors](#troubleshooting-login-errors)
   - [Error Message Overview](#error-message-overview)
   - [Common Errors and How to Resolve Them](#common-errors-and-how-to-resolve-them)
5. [Notice](#notice)

---

## Overview

The SEF system supports two login methods:
- Login using a **Qualified Electronic Certificate**
- Login using **two-factor authentication**

This guide describes **only the login process using a Qualified Electronic Certificate**, which is the standard method for business users and legal entities.

---

## Prerequisites

Before logging into SEF using a qualified electronic certificate, ensure that the following requirements are met:

- A valid **Qualified Electronic Certificate**
- A **smart card reader** installed and properly connected to your computer
- Required **certificate middleware software** installed (provided by the certificate issuer)
- A stable internet connection
- A supported and up-to-date web browser

Without these prerequisites, login cannot be completed successfully.

---

## Login Procedure Using a Qualified Electronic Certificate

### Step 1 – Access the SEF Portal

**Summary**  
The login process starts on the official SEF portal.

**Steps**  
1. Open the SEF portal in your web browser:  
   https://efaktura.mfin.gov.rs  
2. On the home page, click **“Prijavi se” / “Sign In”**

> **Result**  
> The system initiates the login process and prepares to redirect you to identity verification.


![SEF home page – Sign In button](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-1.png)

*Figure 1: SEF home page showing the “Prijavi se / Sign In” button used to start the login process*

---

### Step 2 – Redirect to the Electronic Identification Portal

**Summary**  
SEF redirects you to the national Electronic Identification Portal, which is used to verify your identity.

**Steps**  
1. Wait for automatic redirection after clicking **Sign In**  
2. Insert your **qualified electronic certificate** into the smart card reader  
3. On the portal, select **Login using Qualified Electronic Certificate**

> **Result**  
> The Electronic Identification Portal is displayed and ready to authenticate your electronic certificate.

![Electronic Identification Portal – login options](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-2.png)

*Figure 2: Electronic Identification Portal showing available login options*

---

### Step 3 – Select Certificate-Based Login

**Summary**  
The system requires explicit confirmation to proceed with certificate-based authentication.

**Steps**  
1. Click **“Prijavi se” / “Sign In”** under the **Qualified Electronic Certificate** option

> **Result**  
> The system prompts you to enter the PIN associated with your certificate.

![Electronic Identification Portal – certificate login](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-3.png)

*Figure 3: Qualified Electronic Certificate login option selected on the identification portal*

---

### Step 4 – Enter Certificate PIN

**Summary**  
The certificate PIN is used to securely confirm your identity.

**Steps**  
1. Enter the **PIN code** provided by your certificate issuer  
2. Confirm the entry

> **Result**  
> Your identity is successfully authenticated.

---

### Step 5 – Successful Authentication and SEF Access

**Summary**  
After successful authentication, the system grants access to SEF.

**Steps**  
_No user action required._

> **Result**  
> You are redirected back to SEF and logged into your account.  
> The SEF dashboard is displayed according to your assigned permissions.

![SEF dashboard – successful login](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-final.jpg)

*Figure 4: SEF dashboard displayed after successful authentication*

---

## Troubleshooting Login Errors

### Error Message Overview

If certificate-based login cannot be completed, the Electronic Identification Portal may display an error message.

The example below shows a typical error message that may appear during login.

![eID login error message](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-greska.png)

*Figure 5: Example of an error message displayed when certificate-based authentication fails*

---

### Common Errors and How to Resolve Them

| Error Description | Possible Cause | What the User Should Do |
|------------------|---------------|--------------------------|
| Certificate not detected | Smart card reader is not connected or powered | Check that the card reader is properly connected and the indicator light is on |
| Certificate card not recognized | Card is not fully inserted or incorrectly oriented | Reinsert the card and ensure correct orientation |
| Certificate software missing | Required middleware is not installed | Install the software provided by your certificate issuer |
| Browser incompatibility | Browser is not properly configured | Restart the browser or use a supported browser |
| Certificate not found | Certificate is not visible in system certificate storage | Verify that the certificate appears in system certificate settings |
| Multiple certificate providers detected | Conflicting certificate software installed | Remove unused certificate software and retry login |

If the issue cannot be resolved using the steps above, contact SEF customer support for further guidance.

---

## Notice

> This guide is a simplified technical document created for portfolio demonstration purposes.  
>  
> It summarizes publicly available SEF login workflows using a qualified electronic certificate to showcase user-focused technical writing.  
>  
> For full and up-to-date instructions, refer to the official documentation published by the Serbian Ministry of Finance on the SEF portal.
