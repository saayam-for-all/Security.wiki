# 🛡️ Security Team – Minutes of Meeting

**Purpose**  
This page documents the minutes of our weekly Security Team meetings. It captures key discussions, attendees, action items, and security updates from each team member.

---

<details>
<summary><strong>Meeting – 10/30/2026</strong></summary>

### 📅 Date
October 30, 2026  

### 🎯 Meeting Leads
- **Project Manager:** Yuvraj Bhagat 

### 👥 Attendees
- Yuvraj Bhagat
- Abhijeet Lande  
- Amirithavarshini Gurupandian  
- Siddhi Kelkar  
- Parul Sharma

## 1️⃣ Meeting Overview
### Security Team – Weekly Status Update (October 30, 2026)

**Issue #2 – Abhijit & Parul**
- Security report uploaded; implementation of security control proofs is pending.
- No blockers reported. Completion timeline TBD.

**Issue #22 – Siddhi & Amiritha**
- Identified 39 IAM users across 5 groups with Lambda admin permissions, posing potential privilege escalation risks. Also identified 10 IAM users and 4 roles with sensitive KMS/database access.
- Removed dormant IAM accounts and identified 4 users with access keys inactive for over 90 days.
- Awaiting confirmation regarding Kritika G's account and whether unused access keys can be safely disabled.

**Overall Status:** In Progress | Security findings under review.

---
</details>

<details>
<summary><strong>Meeting – 10/09/2026</strong></summary>

### 📅 Date
October 09, 2026  

### 🎯 Meeting Leads
- **Project Manager:** Yuvraj Bhagat 
- **Tech Lead:** Vijay Paul Vuppidi  

### 🧩 Meeting Type
Weekly Security Meeting  

### 👥 Attendees
- Yuvraj Bhagat
- Vijay Paul Vuppidi
- Abhijeet Lande  
- Amirithavarshini Gurupandian  
- Siddhi Kelkar  

## 1️⃣ Meeting Overview
Discussion focused on current task progress, security configurations, User onboarding and offboarding, and future security initiatives.

---


</details>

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


<details>
<summary><strong>Meeting – 01/30/2026</strong></summary>

### 📅 Date
January 30, 2026  

### 🎯 Meeting Leads
- **Project Manager:** Amrapali Milind Waghmare, Vedant Bhatambrekar 
- **Program Manager:** Krishna Madabushi  

### 🧩 Meeting Type
Weekly Security Meeting  

### 👥 Attendees
- Krishna Madabushi  
- Salman Wajid  
- Bharat Gurbaxani  
- Vedant Bhatambrekar  
- Amrapali Milind Waghmare  

---

## 1️⃣ Meeting Overview
Discussion focused on task progress, test runs, documentation approvals, production app setup, and group management for the DevSecOps and security team.

---

## 2️⃣ Task Progress

### 🧑‍💻 Salman – Credentials
- Waiting for credentials to proceed with assigned tasks.

---

### 🧪 Bharat – Test Runs & Documentation
- Test run was successful.  
- Informed **Rao** and is now waiting on documentation approval.  
- Production app link has been set up.

---

### 📌 Issue Progress
- **Issue 27** progress is expected to be completed and closed by next week.

---

### 👥 Team Management (Project Manager – Amrapali)
- Removed inactive members from the group.  
- Only members who are active in **DevSecOps and Security** were kept.

---

</details>


<details>
<summary><strong>Meeting – 02/06/2026</strong></summary>

### 📅 Date
February 6, 2026  

## 🎯 Meeting Type
Weekly Security Meeting  

---

## 👥 Attendees
- Salman  
- Vedant  
- Amrapali  

---

## 1️⃣ Meeting Overview
- Limited attendance for this session.
- No major updates were shared.
- Meeting was concluded early due to lack of significant progress updates.

---

## 2️⃣ Updates

### 🧑‍💻 Salman
- No major progress updates reported.

---

## 📢 Communication Update

- Vedant posted a message in the WhatsApp group requesting all team members to:
  - Update their respective tasks  
  - Add the latest comments and status updates  

---

## 🚧 Action Items
- Resume regular progress tracking in the next meeting.

</details>



<details>
<summary><strong>Meeting – 02/20/2026</strong></summary>

### 📅 Date
February 20, 2026  

### 🎯 Meeting Leads
- **Project Managers:** Amrapali Milind Waghmare, Vedant Bhatambrekar 
- **Program Manager:** Krishna Madabushi  

### 🧩 Meeting Type
Weekly Security Meeting  

### 👥 Attendees
- Krishna Madabushi  
- Salman Wajid  
- Vedant Bhatambrekar  
- Amrapali Milind Waghmare  

---

## 🎯 Discussion Topics
- Software & Asset Management
- IAM Roles & EC2 Testing
- Lambda Visibility & Blockers
- DevSecOps Coordination
- Issue Status Updates

---

## 👥 Updates

### 🧑‍💻 Salman – EC2, IAM & Lambda

- EC2 instance testing is in progress.
- Confirmed EC2 instance is **not public-facing**.
- Blocker identified related to **IAM role configuration**.
- Coordination required with **DevSecOps team** to resolve IAM issue.
- Lambda requires proper visibility setup.
- Krishna assisted regarding Lambda access/visibility.
- API call script support provided by Salman.
- Lambda task currently facing a blocker.

### 🧪 SonarQube Update

- As per Rao, no need to focus on **SonarQube testing** for now.
- Update on related work will be shared later this week.

---

## 📌 Issue Updates

- **Issue #27** has been closed. (Updated by Krishna)

---

## 🔄 Follow-ups

- Approaching **Manoj Kumar, Rajas and Rohit** for updates.

---

### 👥 Team Management (Project Manager – Vedant, Amrapal)
- Removed inactive members from the group.  
- Only members who are active in **DevSecOps and Security** were kept.

---
</details>


<details>
<summary><strong>Meeting – February 27, 2026</strong></summary>

## 🎯 Meeting Type
Weekly Security Meeting

### 📅 Date
February 27, 2026  

### 🎯 Meeting Leads
- **Project Managers:** Vedant Bhatambrekar, Amrapali Milind Waghmare 
- **Program Manager:** Krishna Madabushi   

---

## 👥 Attendees
- Vedant (Project Manager)  
- Rohit Kumar Reddy Sakam  
- Krishna Madabushi  

---

## 1️⃣ Discussion Topic
- Review of updates and work aligned with defined project phases.  
- Focus on **Phase 1: QA Environment Preparation & Security Maturity Planning**.  
  - Assigned to: Bharat and Rohit  

---

## 2️⃣ Updates

### 👨‍💻 Rohit – Phase 1 (Issue #23)

- Prepared and presented draft documents related to Phase 1.
- Work linked to **Issue #23**.

#### 📄 Drafts / Documents Prepared:
- Requirements for QA – Security Measures Evaluation  
- QA Security Checklist (In Progress)  
  - Structured as a requirements-based checklist  
- Two draft architecture-focused documents:
  - AWS-specific security draft  
  - Complete Saayam Architecture security draft  
- Included key security measures for evaluation and implementation  

---

## ⚠️ Heads-up from Krishna

### 📌 Issue #28
- Rohit to prepare **penetration test (pentest) cases**.
- These test cases must be ready before deployment in the CDN network.
- Expected to be taken up after next week.

---

## 📢 PM Discussion / Action Items

- Follow up with team members who:
  - Did not attend the meeting  
  - Have not provided updates  
- Mention and tag concerned members in the group for accountability and status updates.

---

## 🚧 Action Items Summary

- Rohit to continue progress on QA security checklist (Issue #23).
- Rohit to prepare pentest cases for CDN deployment (Issue #28).
- PM to follow up with non-attending or non-updating members.

</details>


<details>
<summary><strong>Meeting – March 27, 2026</strong></summary>

## 🎯 Meeting Type
Weekly Security Meeting  

---

## 👥 Attendees
- Vedant  
- Parul Sharma  
- Krishna Madabushi  
- Amrapali  
- Vijay Paul Vuppidi  
- Bharat Gurbaxani  

---

## 1️⃣ Meeting Overview
- Introduction of new team members and onboarding updates.
- Review of active task progress across security and DevSecOps workstreams.
- Discussion on pending testing dependencies and task ownership.

---

## 2️⃣ Team Updates

### 👋 New Joiners – Parul & Vijay

#### 👩‍💻 Parul Sharma
- Parul joined the meeting as a new team member and gave a brief introduction.
- Krishna walked her through the available documentation and current IDP-related work.
- Krishna will create a new issue for Parul next week so she can begin contributing to an assigned task.

#### 👨‍💻 Vijay Paul Vuppidi
- Vijay also recently joined the team last week.
- Krishna and Rohit walked Vijay through current tasks.
- Vijay will support Rohit on **access control-related work**.
- Rohit shared reference documents, which Vijay is currently reviewing.
- Vijay was advised to go through the framework and implementation steps documented for the task.

---

## 3️⃣ Task Progress

### 🧪 Bharat – Task #25
- Handling **Task #25**.
- Configuration and testing work has been completed.
- Task has been pushed to the front-end team for validation/testing.
- Waiting for feedback from the front-end team before closing the task.
- Follow-up has already been done from Bharat’s side.
- Bharat also mentioned additional DevSecOps work outside this meeting:
  - Working on **external IDP** tasks.

---

### 📌 Krishna – Issue #28
- **Issue #28** requires a new web instance for testing.
- Waiting for the DevSecOps team to deploy a new test instance.
- Krishna will proceed with testing once the instance is available.

### 🙋 Additional Support
- Bharat volunteered to take the task/support related work if required.

---

## 👥 PM / Team Management Update
- Krishna removed inactive members from community groups.
- This cleanup was done based on the tracking sheet shared by the PM team.

---

## 🚧 Action Items
- Krishna to create a new issue for Parul next week.
- Vijay to continue reviewing access control documentation and support Rohit.
- Bharat to follow up with front-end team and close Task #25 after confirmation.
- DevSecOps team to deploy new web instance for Issue #28 testing.

</details>

<details>
<summary><strong>Meeting – April 3, 2026</strong></summary>

## 🎯 Meeting Type
Weekly Security Meeting  

---

## 1️⃣ Meeting Overview
- Discussion focused on issue status updates and progress tracking.
- Key decision point on whether to close certain issues or continue working on them.
- Updates shared on External IDP development and testing.

---

## 2️⃣ Issue Updates

### 📌 Issue #22
- Currently **in progress**.

### 📌 Issue #23
- **Submitted**.
- Waiting for **approval/review from Krishna**.

---

## 3️⃣ Task Progress

### 🧪 Bharat – Issue #25 (External IDP)

- Working on **External IDP implementation**.
- Development is built on top of the existing setup.
- Testing is currently being performed using **Postman**.
- Facing a few issues that still need to be resolved.

---

## 👥 DevSecOps Coordination
- DevSecOps team involvement required for resolving pending issues and supporting progress.

---

## ⚠️ Key Discussion Point
- Decision pending on:
  - Closing the issue  
  - OR continuing further work based on feedback and testing results  

---

## 🚧 Action Items
- Krishna to review and approve **Issue #23**.
- Bharat to resolve remaining issues in External IDP testing.
- Team to decide on closure vs continuation of pending issues.
- Coordinate with DevSecOps team for blockers and support.

</details>

<details>
<summary><strong>Meeting – April 10, 2026</strong></summary>

## 🎯 Meeting Type
Weekly Security Meeting  

---

### 🎯 Meeting Leads
- **Project Managers:** Vedant Bhatambrekar, Amrapali Milind Waghmare 
- **Program Manager:** Krishna Madabushi   

---

## 👥 Attendees
- Vedant
- Amrapali
- Rohit
- Krishna
- Vijay
- Parul

## 1️⃣ Meeting Overview
- Discussion focused on vulnerability management, MFA implementation, and task prioritization.
- Reviewed progress on existing issues and reassigned responsibilities where needed.
- Alignment on high-priority security tasks and timelines.

---

## 2️⃣ Issue & Task Updates

### 📌 Issue #23 – Vulnerability Task
- Moved in the last meeting.
- Currently **waiting for Krishna’s review** before closure.
- Rohit has been asked to **create a report** for this task.

---

### 🔐 MFA (Multi-Factor Authentication) Discussion

#### 👥 Krishna, Rohit & Vijay
- Discussion on:
  - MFA for root accounts  
  - Over-permissive roles  
  - Admin access controls  
- Rohit faced an issue while setting up MFA (unable to add a device).
- Krishna addressed the issue:
  - Will **add required policy access** so Rohit and Vijay can proceed.
- General discussion on enforcing MFA across the **Saayam system**.
- Krishna will **consult Rao** regarding enforcing MFA.

---

## 3️⃣ Task Assignments & Collaboration

### 👨‍💻 Rohit & Vijay
- To **prioritize risks** and enable security controls accordingly.
- Vijay:
  - Reviewed credential reports.
  - Will coordinate with Rohit and continue progress.
  - Expected to potentially **close the task soon**.
- Estimated timeline:
  - **14 days** to complete the task.
  - Marked as **high priority**.

---

### 👩‍💻 Parul
- Was unwell and could not make progress.
- Will **connect with Krishna** and resume work.

---

## 4️⃣ Krishna – Updates

### 📌 Issue #28
- Discussed with Rashmi.
- Requires **design changes**.
- Work to begin next week.
- Marked as **not high priority**.

### 📌 Issue #30
- Newly created issue.
- Krishna and Bharat will work on it.
- Marked as **high priority**.
- Target completion: **within 7 days**.

### 🔧 Additional Updates
- Krishna shared screen and:
  - Walked through flowchart
  - Explained next steps to Rohit and Vijay  
- Will provide **Lambda access** to required members.

---

## 👥 Resource Update
- Salman has left the organization.
- His tasks will be reassigned to a new team member once onboarded.

---

## 🚧 Action Items
- Krishna to review and close **Issue #23**.
- Rohit to prepare vulnerability report.
- Krishna to add policies for MFA setup (Rohit & Vijay).
- Krishna to consult Rao on enforcing MFA.
- Vijay & Rohit to prioritize risks and implement controls.
- Krishna & Bharat to complete **Issue #30** within 7 days.
- Resume work on Issue #28 after design alignment.
- Reassign Salman’s tasks to new joiner.

</details>