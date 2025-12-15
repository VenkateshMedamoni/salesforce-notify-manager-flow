# 🔔 Auto Notify Manager Flow

### 📘 Overview
This Salesforce Record-Triggered Flow automatically notifies a manager whenever an **Opportunity** price is more than **100,000**.  
It retrieves the Opportunity Owner’s manager and creates a follow-up **Task** to ensure leadership visibility on key deals.

---

### ⚙️ Key Features
- **Trigger:** On Opportunity record update → Amount = “>100,000”  
- **Automation:** Automatically creates a **Task** assigned to the Opportunity Owner’s Manager  
- **Task Details:**
  - **Subject:** “Opportunity price is >100,000”
  - **Description:** Contains Opportunity name, amount, and account
  - **Status:** Not Started
  - **Priority:** Normal
- **Error-Handled:** Safeguards against missing managers or invalid email addresses  
- **Extensible:** Can be expanded to send an email alert or Slack notification

---

### 🧠 Business Impact
- Improves **management visibility** into overpriced deals  
- Ensures timely **follow-up** and recognition of sales activity  
- Reduces **manual reporting** overhead for sales reps  
- Enables **consistent communication** across the sales hierarchy  

---

### 🧩 Flow Components
| Type | Label | Purpose |
|------|--------|----------|
| **Start** | Opportunity Record Trigger | Detects when Amount = >100,000 |
| **Get Records** | Get Opportunity Owner’s Manager | Fetches the User record for the manager |
| **Create Records** | Create Task for Manager | Creates a Task assigned to that manager |
| **Decision** | Verify Manager Exists | Ensures a valid manager record before creation |

---

### 🧰 Tools & Technologies
- Salesforce Flow Builder (Winter ’26+ UI)  
- Record-Triggered Flows  
- Get Records & Create Records Elements  
- Assignment & Formula Resources  
- Salesforce CLI (`sf`) for retrieval and deployment  
- GitHub for version control  

---

### 🚀 How to Deploy
1. Clone the repository:
   ```bash
   git clone https://github.com/VenkateshMedamoni/salesforce-notify-manager-flow.git
