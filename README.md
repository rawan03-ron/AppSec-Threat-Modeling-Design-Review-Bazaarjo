# 🏗️ AppSec Design Security Review & Threat Modeling Report (`Bazaarjo`)

**AppSec Engineer:** Rawan Semrin  
**Target Feature:** Bazaarjo — *"Deleted User Data Request"* Self-Service Portal  
**Program:** NCSC — Masar Cybersecurity Training (Application Security & Threat Modeling)  
**Methodology:** Four-Question Threat Modeling Framework (`What are we building?` / `What can go wrong?` / `What are we going to do about it?` / `Did we do a good job?`)  
**Classification:** `TLP:WHITE` — Application Security & Architecture Portfolio Case Study  

---

## 1. Threat Modeling Analysis (`Four Core Questions`)

### 1.1 What Are We Building?
We are designing a self-service data retrieval workflow for **Bazaarjo** enabling users who have previously deleted their accounts to securely request and download their historical order receipts (`3 months`, `6 months`, or `Lifetime`). The system accepts a registered email address or phone number, verifies ownership via a One-Time Password (`OTP`), queries archived order records from AWS `S3`, generates a `PDF` statement, and delivers a secure download link.

### 1.2 What Can Go Wrong? (`Abuse Cases & Design Flaws`)

| Threat Category | Attack Scenario / Design Flaw | Security & Privacy Impact |
| :--- | :--- | :--- |
| **`OTP` Brute-Forcing** | Guessing the weak `6-digit` OTP due to unlimited verification attempts and long expiration windows. | Unauthorized account verification and disclosure of sensitive customer purchase histories. |
| **Account Enumeration** | Submitting arbitrary emails/phone numbers to observe distinct API responses (`User Found` vs. `Not Found`). | Leakage of former Bazaarjo customer identities (`PII` enumeration) for targeted phishing. |
| **Insecure Direct Object Reference (`IDOR`)** | Predictable static `S3` paths (`s3://bazaarjo-archive-data/<user_id>.pdf`) without access controls. | Unauthenticated horizontal privilege escalation allowing attackers to download any user's `PDF` receipt. |
| **Resource Exhaustion (`DoS`)** | Automated bots flooding the `Data Request API` and `Data Generation Service` with PDF rendering jobs. | Service degradation, elevated AWS compute/SMS costs, and denial of service for legitimate users. |
---

### 1.3 What Are We Going to Do About It? (`Proposed Security Controls`)
To enforce **Defense-in-Depth**, the architecture was redesigned with the following mandatory controls prior to development sign-off:

* **Edge & Bot Protection (`Green Controls`):** Added frontend **CAPTCHA** verification, a dedicated **Input Validation Layer**, and a strict **Rate Limiter (`3 requests/hour` per `IP + Email/Phone`)** to neutralize automated enumeration and PDF-generation `DoS` floods.
* **Anti-Enumeration & `OTP` Hardening (`Red Controls`):**
  * Standardized API responses to return a uniform generic message (*"If an account matches, an OTP has been sent"*).
  * Upgraded OTP length from **`6` to `8` digits**, enforced a **`10-minute` TTL**, and added an account lockout after **`5` failed attempts**.
* **Authenticated Service-to-Service Flow:** Issued a short-lived **`JWT` Token** upon successful OTP validation, required by the `Data Generation Service` alongside secondary `OTP/Token DB` verification before querying `Historical Data Storage`.
* **Cryptographic & `S3` Access Hardening:** Encrypted generated `PDF` files with **`AES-256`** prior to storage, randomized `S3` object keys using **`UUID` paths**, and replaced static links with **`15-minute` AWS `S3` Pre-Signed URLs**.
* **Centralized Audit Logging:** Integrated an **`Audit Log Service`** recording source IP, timestamp, and hashed identity for every request.

### 1.4 Did We Do a Good Job? (`Verification & Security Testing Plan`)
Yes—the updated architecture eliminates unauthenticated enumeration, `IDOR`, and `OTP` brute-force paths. Pre-release validation requires:
1. **Penetration Testing:** Automated brute-force and replay testing against the `Rate Limiter`, `8-digit OTP` lockout threshold, and `JWT` authorization boundaries.
2. **Cloud Security Configuration Audit:** Verifying that the `bazaarjo-archive-data` `S3` bucket blocks all public ACLs (`Block Public Access: ON`), enforces default encryption, and restricts `Pre-Signed URL` generation to a least-privilege `IAM` role.
3. **API Fuzzing & Differential Response Testing:** Fuzzing identity endpoints to confirm identical HTTP status codes, payload lengths, and response timing for existing versus non-existing deleted accounts.

---

## 2. Hardened System Architecture Diagram (`Draw.io`)

* **Blue Components:** Original baseline application services (`Frontend`, `Data Request API`, `Deleted Users DB`, `Historical Data Storage`, `PDF Generation`).
* **Green Components:** Newly introduced preventative and detective controls (`CAPTCHA`, `Input Validation Layer`, `Rate Limiter`, `JWT Token`, `Audit Log Service`).
* **Red Components:** Hardened/remediated components (`Generic Anti-Enumeration Response`, `8-digit OTP / 10m TTL`, `AES-256 Encrypted PDF`, `UUID S3 Pre-Signed URL — 15m`).

<p align="center">
  <img src="images/01-hardened-architecture-diagram.png" alt="Modified AppSec Architecture Diagram for Deleted User Data Request" width="900" />
</p>
