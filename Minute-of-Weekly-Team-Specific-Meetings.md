# 🛡️ Security Team – Minutes of Meeting

**Purpose**  
This page documents the minutes of our weekly Security Team meetings. It captures key discussions, attendees, action items, and security updates from each team member.

---

<details>
<summary><strong>Meeting – 01/16/2026</strong></summary>

### 📅 Date
January 16, 2026  

### 🎯 Meeting Leads
- **Project Manager:** Amrapali Milind Waghmare  
- **Program Manager:** Krishna Madabushi  

### 🧩 Meeting Type
Weekly Security Meeting  

### 👥 Attendees
- Rajas Ronghe  
- Rohit Kumar  
- Uzair  
- Bharat  

---

## 1️⃣ Meeting Overview
Discussion focused on current task progress, cloud security configurations, QA environment preparation strategy, and future security initiatives including GenAI security.

---

## 2️⃣ Task Progress

### 🔐 Rajas – AWS RDS Security
- Reviewed AWS security for RDS.
- Observed:
  - No login tracking for database events.
  - No security alarms configured on RDS instance logs.
  - Only view permissions available.
- **Action:** Krishna suggested reaching out to **Aishwarya** for guidance on access and next steps.

---

### ☁️ Uzair – CloudWatch Monitoring
- Working on CloudWatch setup at a high level.
- Expected to complete in the next couple of days.

---

### 🧪 Bharat – Meta Account Testing
- Performed Meta account testing using his personal account.
- Requested creation of a new test account.
- Krishna assisted with the account setup process.

---

### 🌐 Rohit – Web Testing
- Currently blocked due to unavailability of QA environment.
- Assigned alternate tasks until QA environment becomes available.

---

## 3️⃣ Knowledge Sharing & Strategy

### 🏗️ QA Environment Security Strategy (Krishna)

**Phase 1 – Design**
- Define a security map across multiple risk levels:
  - High Risk  
  - Medium Risk  
  - Low Risk  
- Identify required security controls for each risk category.

**Phase 2 – Maintenance**
- Establish baseline controls for the development environment.
- Assign ownership of tasks and responsibilities.

**Phase 3 – Implementation**
- Define how security issues should be handled during development.
- Standardize remediation and review processes.

**Goal:**  
Make QA a structured, secure environment where every team member takes ownership and responsibility for security.

---

### 🤖 GenAI Security Discussion (Bharat)
- Bharat suggested exploring **LLM and GenAI security** as part of the security roadmap.
- Krishna recommended discussing this further with the **GenAI Program Manager (PM)**.

---

## ✅ Action Items

| Action | Owner |
|--------|--------|
| Connect with Aishwarya regarding RDS access and security configuration | Rajas |
| Complete CloudWatch setup | Uzair |
| Continue Meta account testing with new account | Bharat |
| Work on alternate tasks until QA environment is available | Rohit |
| Define QA security design framework and ownership model | Krishna / Amrapali |
| Explore GenAI security alignment with GenAI PM | Krishna |

</details>

<details open>
<summary><strong>Meeting – 01/23/2026</strong></summary>

### 📅 Date
January 23, 2026  

### 🎯 Meeting Leads
- **Project Manager:** Amrapali Milind Waghmare, Vedant Bhatambrekar  
- **Program Manager:** Krishna Madabushi  

### 🧩 Meeting Type
Weekly Security Meeting  

### 👥 Attendees
- Rajas Ronghe  
- Rohit Kumar  
- Uzair  
- Bharat
- Salman
- Amrapali
- Vedant  

---

## 1️⃣ Phase Assignments & Ownership
The team has been structured into three primary phases to streamline security controls and ownership.

| Phase | Owners |
| :--- | :--- |
| **Phase 1** | Bharat, Rohit |
| **Phase 2** | Rajas, Salman |
| **Phase 3** | Uzair, Krishna |

---

## 2️⃣ Meeting Overview
Discussion focused on current task progress, cloud security configurations, and the official handover of phases. A significant portion of the meeting was dedicated to onboarding **Salman**, who will be taking over new tasks. Bharat provided a walkthrough of the security team's technical environment.

---

## 3️⃣ Task Progress

### 🔐 Rajas – AWS RDS Security
* **Task 22:** Working on IAM management and modifying security governance scripts. Reviewing CIS control documentation.
* **Task 4:** Currently on Halt; awaiting discussion with Krishna regarding previously provided documentation.

### ☁️ Uzair – CloudWatch Monitoring
* **Task 26:** Noted as closed by another team. 
* **Action:** The issue is officially moved to Done.

### 🧪 Bharat – Meta Account Testing
* **Status:** Facing a blocker where the Meta developer account is not being created. The AWS Creds issue was resolved by the DevSecOps team.

### 🌐 Rohit – Web Testing
* **Status:** Currently blocked due to unavailability of QA environment.
* **Action:** Requires specific inputs/imports from Krishna to proceed.

### 🆕 Salman – New Join / Task 20
* **Onboarding:** Salman has officially joined the team. 
* **Handoff:** Bharat explained the technical requirements and security environment. Salman is working on **Task 20**.

---

## 4️⃣ Knowledge Sharing & Strategy

### 🔍 Vulnerability & Risk Management
* **Vulnerability Assessment Report:** The report must be shared with Phase 1 and Phase 2 teams. 
* **Strategy:** Focus on vulnerability prioritization and implementing security controls specifically within the **QA environment**.
* **Risk Management (Issues 19-23):** New issues have been identified. All team members are asked to review these.

### 🛠️ Resource Requests
* **DevSecOps Lead:** Request sent to Krishna to identify/assign a DevSecOps lead for the project.

---


</details>