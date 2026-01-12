# Logging into SEF Using a Qualified Electronic Certificate

**Document Type:** User-Focused Technical Guide  
**Domain:** Serbian Electronic Invoice System (SEF)  
**Target Audience:** Beginner Users  
**Status:** Portfolio Sample  

---

## Overview

The SEF system supports two login methods:
- Login using a **Qualified Electronic Certificate**
- Login using **two-factor authentication**

This guide describes **only the login process using a Qualified Electronic Certificate**, which is the standard method for business users.

---

## Prerequisites

Before logging into SEF using a qualified electronic certificate, ensure that you have:

- A valid **Qualified Electronic Certificate**
- A **smart card reader** installed and connected to your computer
- Required **software for reading certificate data** installed  (middleware provided by the certificate issuer)
- Reliable internet connection
- A supported and up-to-date web browser

Without these prerequisites, login will not be possible.

---

## Login Procedure Using a Qualified Electronic Certificate

### Step 1 – Open the SEF Portal

Open the SEF system in your web browser:

https://efaktura.mfin.gov.rs

Click the **“Prijavi se” / “Sign In”** button on the home page.

![SEF home page – Sign In button](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-1.png)


---

### Step 2 – Redirect to the Electronic Identification Portal

After clicking **Sign In**, the system automatically redirects you to the **Electronic Identification Portal**, where available login options are displayed.

This portal is used to securely verify your identity before granting access to SEF.

1. Insert your **qualified electronic certificate** into the card reader  

2. Select the option **Login using Qualified Electronic Certificate**


![SEF home page – Electronic Identification Portal](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-2.png)


---

### Step 3 – Select Certificate-Based Login

After selecting **Login using Qualified Electronic Certificate**, click the **“Prijavi se” / “Sign In”** button to continue.



![SEF home page – Login using Qualified Electronic Certificate](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-3.png)

---

### Step 4 – Enter Certificate PIN

A prompt will appear requesting the **PIN code** associated with your qualified electronic certificate.

- Enter the PIN exactly as provided by the certificate issuer
- Confirm the entry

---

### Step 5 – Successful Authentication and Redirect

After successful PIN verification:

- Your identity is confirmed
- The system automatically redirects you back to SEF
- You are logged into your SEF account

The SEF dashboard is displayed, and you can begin using the system according to your assigned permissions.

![SEF home page – final](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-final.jpg)

---

## Common Login Issues

If login is unsuccessful, check the following:

- The certificate card is correctly inserted into the reader
- The card reader is properly installed
- The correct PIN was entered
- The certificate is valid and not expired
- Internet connection is stable

If problems persist, contact your system administrator or certificate issuer.

![SEF home page – greske](https://raw.githubusercontent.com/Olivera-Tabajica/Technical-writing-portfolio/main/sef-greska.png)

---

## Notice

> This guide is a simplified technical document created for portfolio demonstration purposes.  
> It summarizes publicly available SEF login workflows using a qualified electronic certificate to showcase user-focused technical writing.  
> For full official instructions, refer to:  
> https://www.efaktura.gov.rs/view_file.php?file_id=314

> No real credentials or sensitive organizational data are included.
