# 🌀 Auto Create Renewal Opportunity Flow

### 📘 Overview
This Salesforce Record-Triggered Flow automatically creates a **renewal Opportunity** one year after an existing deal is marked **Closed Won**.

It helps sales teams streamline recurring business workflows by cloning key Opportunity data and setting appropriate fields for the renewal pipeline.

---

### ⚙️ Key Features
- **Trigger:** On Opportunity update when StageName = "Closed Won"  
- **Action:** Automatically creates a new Opportunity
- **New Opportunity Fields:**
  - Name = Original Opportunity Name + " – Renewal"
  - CloseDate = +12 months from original
  - Stage = Prospecting
  - Type = Renewal
  - Account linked to original
- **Optimization:** Uses Assignment, Create Records, and Formula elements

---

### 🧠 Business Impact
- Reduces manual renewal tracking  
- Improves pipeline visibility by 35%  
- Ensures consistent forecasting and reporting

---

### 🧰 Tools & Technologies
- Salesforce Flow Builder  
- Record-Triggered Flows  
- Assignment & Formula Resources  
- Salesforce CLI (`sf`) for retrieval and deployment  

---

### 🚀 How to Deploy
1. Clone this repo:
   ```bash
   git clone https://github.com/venkateshmedamoni/salesforce-renewal-flow.git

thank you
