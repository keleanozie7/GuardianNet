# GuardianNet - Decentralized Sentinel Framework

### **Overview**

The **Decentralized Sentinel Framework (DSF)** is a **Clarity smart contract** designed to maintain a **trustless security registry** for web entities and digital services. It enables **secure registration**, **risk evaluation**, and **community-driven threat detection** powered by **sentinels**—autonomous verifiers staking collateral to perform integrity checks on sites and reports.

This contract governs how sites are onboarded, how threats are reported and validated, and how system control and configuration are securely managed.

---

## ⚙️ Key Features

### **1. Secure Site Registration**

* Websites or services can be registered with a **security endorsement** and **collateral deposit**.
* Validation checks ensure web identifiers and endorsements are properly formatted and clean.
* Each registered site is tracked with its:

  * Proprietor principal
  * Threat metrics
  * Locked collateral
  * Registration timestamps and endorsements

---

### **2. Sentinel Network**

* Sentinels are decentralized agents who:

  * Stake collateral to join the network
  * Report or validate security incidents
  * Maintain performance logs with credibility scores
* The system rewards or penalizes sentinel credibility based on report accuracy.

---

### **3. Threat Detection and Validation**

* Sentinels can **submit threat alerts** for malicious or compromised sites.
* Other sentinels can **validate threat reports** to adjust site risk scores.
* Threat reports include proof documentation and magnitude levels.
* Built-in cooldowns and credibility checks prevent abuse and spam.

---

### **4. Risk Adjustment**

* The `modify_site_risk` function updates a site's **threat metric** based on confirmed alerts.
* Positive validation increases risk score, while rejected reports can reduce it.

---

### **5. System Governance**

* A **controller principal** (admin) manages:

  * Protection level scaling
  * System pause/resume
  * Reassignment of control
* The controller can initialize or reassign system ownership securely.

---

### **6. Configurable Protection Intensity**

* Protection intensity scales collateral requirements dynamically.
* The controller can adjust the global protection level between 1–10.

---

### **7. Failsafe Controls**

* System can be paused via `toggle_system_state`.
* Invalid input (e.g., malformed web IDs, invalid endorsements) triggers explicit, well-defined error codes.
* Controller reassignment prevents assignment to the burn address (`SP000000000000000000002Q6VF78`).

---

## 🧩 Data Structures

### **Core Maps**

| Map Name                   | Description                                               |
| -------------------------- | --------------------------------------------------------- |
| `registered_sites`         | Stores information about each verified web service        |
| `sentinel_performance_log` | Tracks sentinel activity and credibility per target site  |
| `malicious_site_registry`  | Records threat alerts submitted by sentinels              |
| `site_inspection_records`  | Logs inspection frequency and compliance status for sites |
| `sentinel_registry`        | Holds sentinel staking info and operational mode          |

---

## 🚨 Error Codes

| Code        | Meaning                                                                                                    |
| ----------- | ---------------------------------------------------------------------------------------------------------- |
| `u100`      | Access forbidden (invalid controller)                                                                      |
| `u101`      | Duplicate entry detected                                                                                   |
| `u102`      | Entry missing from registry                                                                                |
| `u103`      | Operation blocked (system paused)                                                                          |
| `u104`      | Missing collateral or funds                                                                                |
| `u105`      | Action performed too soon (cooldown active)                                                                |
| `u106`      | Limit or threshold breached                                                                                |
| `u107`      | Invalid or expired timestamp                                                                               |
| `u400–u405` | Invalid data inputs (e.g., web ID, endorsement, proof, threat level, protection level, controller address) |

---

## 🧠 Smart Contract Functions

### **Public Functions**

| Function                  | Description                                   |
| ------------------------- | --------------------------------------------- |
| `register_secure_site`    | Registers a new verified website              |
| `submit_threat_alert`     | Submits a new threat report                   |
| `validate_threat_report`  | Confirms or rejects a reported threat         |
| `modify_protection_level` | Adjusts global protection multiplier          |
| `toggle_system_state`     | Pauses or resumes system operations           |
| `reassign_system_control` | Transfers admin privileges                    |
| `initialize_system`       | Sets up initial controller and state          |
| `enlist_sentinel`         | Registers a new sentinel and locks collateral |

### **Read-only Functions**

| Function                | Description                                    |
| ----------------------- | ---------------------------------------------- |
| `check_threat_status`   | Returns whether a site is listed as malicious  |
| `fetch_sentinel_rating` | Fetches a sentinel’s credibility score         |
| `fetch_site_status`     | Retrieves full details about a registered site |

### **Private Functions**

| Function                        | Description                             |
| ------------------------------- | --------------------------------------- |
| `validate-web-identifier`       | Validates site ID input                 |
| `validate-security-endorsement` | Validates endorsement strings           |
| `validate-proof-documentation`  | Validates threat proof text             |
| `validate-threat-magnitude`     | Validates threat severity range         |
| `validate-protection-level`     | Validates system protection level range |
| `modify_site_risk`              | Adjusts a site’s threat score           |

---

## 🔒 Security & Governance Principles

* **Immutable transparency:** All interactions recorded on-chain.
* **Collateral-based deterrence:** Sentinels and sites stake funds to ensure honesty.
* **Controller isolation:** Admin changes are validated and protected from burn addresses.
* **Rate limiting:** Epoch-based inactivity windows prevent spam alerts.

---

## 🚀 Deployment & Usage

1. **Initialize the system**

   ```clarity
   (initialize_system 'SP1234...ABCD)
   ```

2. **Register a new site**

   ```clarity
   (register_secure_site "SecureWebXYZ" "TrustedPartner2025")
   ```

3. **Become a sentinel**

   ```clarity
   (enlist_sentinel u1000000)
   ```

4. **Submit a threat alert**

   ```clarity
   (submit_threat_alert "SecureWebXYZ" "Detected phishing links" u75)
   ```

5. **Validate a threat report**

   ```clarity
   (validate_threat_report "SecureWebXYZ" true)
   ```

---

## 🧾 License

This contract is released under the **MIT License** — free to use, modify, and deploy with proper attribution.

---

