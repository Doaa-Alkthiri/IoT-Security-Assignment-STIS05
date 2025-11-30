# IoT Security Assignment — STIS_05
**Student Name:** Duaa Balfas  
**Enroll Number:** 22202041040  
**Course:** Special Topics in Information Security (STIS_05)  
**Instructor:** Prof. Ahmed Abuamer  

---

## 📌 Project Overview
This project implements three major components of IoT and Cyber-Physical Systems (CPS) security:

1. **IoT Sensor Data Encryption (AES-GCM)**  
2. **IoT Device Security Lifecycle Simulation**  
3. **(Optional) Secure Boot Hash Verification**

The implementation is contained in the notebook:

IoT_Security_Duaa_balfas_22202041040_ipynb.ipynb

The notebook is executed using **Google Colab**, with clear outputs and screenshots included in the final PDF report.

---

## 📁 Repository Contents
| File | Description |
|------|-------------|
| `IoT_Security_Duaa_balfas_22202041040_ipynb.ipynb` | Main Colab notebook containing all project code and outputs |
| `README.md` | Documentation of the project, explanation, and execution instructions |

---

# 🧩 Part I — IoT Data Encryption Simulation
This section simulates a basic IoT device that collects temperature and humidity readings and encrypts them before transmission.

### ✔ Activities:
- Generate random sensor values (temperature + humidity)  
- Pack them into JSON format  
- Encrypt data using **AES-GCM (Authenticated Encryption)**  
- Simulate secure transmission to the base station  
- Decrypt the ciphertext on the receiver side  

### ✔ Expected Output:
- Sensor reading before encryption  
- Ciphertext + nonce + authentication tag  
- Correctly decrypted data matching original readings  

This demonstrates secure IoT communication using symmetric cryptography.

---

# 🧩 Part II — IoT Device Lifecycle Simulation
This section implements a simulated log of the **five security lifecycle stages** required in embedded/IoT systems.

### ✔ Lifecycle Stages Implemented:
1. **Threat Modeling**  
2. **Secure Boot Initialization**  
3. **Secure Key Injection (Mock Keys)**  
4. **OTA Firmware Update Check**  
5. **Secure Decommissioning (Secrets Wiped)**  

Each step logs a timestamped event to mimic the real device lifecycle.

### ✔ Expected Output:
Example console messages:
[Stage 1] Threat model created...
[Stage 2] Secure boot verified...
[Stage 3] Keys injected securely...
[Stage 4] OTA update verified...
[Stage 5] Device decommissioned, secrets wiped.

---

# 🧩 Part III (Optional) — Secure Boot Verification
This section simulates a simplified version of **Secure Boot** to verify firmware integrity.

### ✔ Activities:
- Store a SHA-256 hash of the simulated firmware  
- Compute a hash on "boot"  
- Compare hashes  

### ✔ Boot Result:
- If hashes match → **BOOT ALLOWED**  
- If tampered → **BOOT REFUSED**  

This demonstrates the concept of a **root of trust** and firmware integrity checks.

---

# ▶️ How to Run the Notebook
1. Open Google Colab: https://colab.research.google.com  
2. Upload the file:
IoT_Security_Duaa_balfas_22202041040_ipynb.ipynb
3. Install required libraries:
```bash
!pip install pycryptodome
4.Run cells in order (Runtime → Run all).

5.View and screenshot the output for PDF submission.

📸 Required Screenshots (for the final PDF)

Your submitted PDF must include:

Sensor data before encryption

Encrypted payload (nonce, ciphertext, tag)

Decrypted sensor data

Lifecycle event logs

Secure boot verification (optional)

Handwritten answers (Q1–Q25)

📤 Submission Instructions

As required by the assignment:

Export notebook outputs + handwritten answers into one PDF.

Upload your notebook to your GitHub repository.

Email the PDF + GitHub link to: info@ahmedabuamer.com

Include:

Full name

Enrollment number

Mobile number

GitHub repository link

Final Notes

This repository demonstrates:

Understanding of IoT vulnerabilities

Lightweight cryptography (AES-GCM)

Secure device lifecycle modeling

Basic firmware integrity verification

The work aligns fully with Assignment STIS_05 requirements.


