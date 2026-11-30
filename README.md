## SailPoint-IIQ IGA Fundamentals Project    
[![SailPoint](https://img.shields.io/badge/SailPoint-IdentityIQ-0033A0?style=for-the-badge)](https://github.com/sanjeev0276/SailPoint-IIQ-IGA-Fundamentals)
[![IGA](https://img.shields.io/badge/IGA-Identity%20Governance-0A2A5A?style=for-the-badge)](https://github.com/sanjeev0276/SailPoint-IIQ-IGA-Fundamentals)
[![JML](https://img.shields.io/badge/JML-Joiner%20Mover%20Leaver-1A5D1A?style=for-the-badge)](https://github.com/sanjeev0276/SailPoint-IIQ-IGA-Fundamentals)
[![Status](https://img.shields.io/badge/Project-Completed-green?style=for-the-badge)](https://github.com/sanjeev0276/SailPoint-IIQ-IGA-Fundamentals)
[![GitHub](https://img.shields.io/badge/GitHub-Repo-9B2C48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sanjeev0276/SailPoint-IIQ-IGA-Fundamentals)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge)](https://www.linkedin.com/in/sanjeev-shrestha-iam/)
[![Excel](https://img.shields.io/badge/Microsoft%20Excel-CSV-4CAF50?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://github.com/sanjeev0276/SailPoint-IIQ-IGA-Fundamentals)

**Author:** Sanjeev Shrestha| U.S. Citizen | Dallas–Fort Worth Area, TX (Shrestha Technologies. <small><i>Personal Lab</i></small>)  
**Target Roles:** IAM/IGA Engineer / Identity Engineer / SailPoint Engineer (2027)  
**Certification Focus:** Preparing for SailPoint Identity Security Engineer  
**Environment:** SailPoint IIQ, GitHub, CSV File, Excel | <small><i>Original project. Fictional data. No affiliation.</i></small>
### 4 Labs Architecture Overview 
 ![Architecture_Overview](Overall-Architecture-Diagram-V3.png)
### 🧭 Quick Navigation and Lab Execution Status
<a id="lab-execution-status"></a>
| Lab       | Focus Area                                | Status    | Jump to Lab                                                                  |
|-----------|-------------------------------------------|-----------|------------------------------------------------------------------------------|
| **Lab 1** | 👥 Identity Foundation | Completed | [Go to Lab 1 >>](#lab-1-RBAC-Model)  |
| **Lab 2** | 🔑 RBAC and Entitlements | Completed | [Go to Lab 2 >>](#lab-2-SAML-SSO-Integration) |
| **Lab 3** | ⚖️ SoD and Policy Violations | Completed | [Go to Lab 3 >>](#lab-3-MFA-Policy)  |
| **Lab 4** | ✍️ Access Certification and Requests | Completed | [Go to Lab 4 >>](#lab-4-JML-Lifecycle) |
---
### 📈 Executive Summary and Business Impact

* **One trusted source for every identity (Lab 1):** HR feed becomes the single truth. No manual accounts, no duplicate identities.
* **Movers get the right access automatically (Lab 1 and Lab 2):** When Ravi moved Finance → IT, he lost Finance access and gained IT access. No leftover access.
* **Leavers lose access fast (Lab 1 and Lab 4):** Contractor was marked Terminated, then all remaining access was revoked and verified gone. No orphan accounts.
* **Fraud risk is caught and fixed (Lab 3):** No one can both create and approve a payment. The violation was found (1), fixed, and re-checked (0).
* * **Every recorded access decision is traceable (Lab 4):** Managers reviewed, approved, and revoked access with a full history — who, what, when. Provides traceable evidence of recorded access reviews, approvals, and revocations. 
---
### 🛠️ Key Skills Demonstrated
* Identity Foundation, SailPoint IIQ, Identity Governance, Identity Cube, Aggregation, Correlation 
* RBAC & Entitlements, HR-Source, Delimited File Connector, HR_Feed.csv, Roles
* SoD & Policy Violations, Remediation
* Access Certification & Requests, Joiner-Mover-Leaver (JML)
  
### 🧰 Technologies Used
| Category | Technologies |
|-----------|-------------|
| IGA Platform | SailPoint IdentityIQ (IIQ) |
| Identity Source | HR-Source, Delimited File Connector, HR_Feed.csv |
| Access Model | RBAC, Roles, Entitlements |
| Governance | SoD Policy, Access Certification |
| Lifecycle | Joiner-Mover-Leaver (JML) |

### 🔍 Detailed Lab Implementations and Visual Proof
<a id="lab-1-RBAC-Model"></a>
#### Lab 1: Identity Foundation
**Key Learnings and Takeaways:**
* HR Is the Authoritative Source: IIQ does not invent identity data — it reflects HR truth. Every test in this lab started with a change in `HR_Feed.csv`, not a manual edit in IIQ. If HR is wrong, IIQ is wrong.
* Correlation with EmployeeID prevents duplicates: Using `EmployeeID` as the Identity + Correlation key ensures one person = one Identity Cube, even when department, title, or email changes. Without it, a Mover becomes two people in IIQ.
* Mover/Leaver start in HR: Ravi moved Finance → IT in HR, IIQ showed IT. Contractor left, HR said Terminated, IIQ showed Terminated.
   But IIQ still said Account = Active. Why? HR Status and Account Status are 2 different things. Turning off the account happens in Lab 04.   
<details>
<summary>🖼️ <b>Click Here to View Lab 1 Diagrams and Screenshots >></b></summary>
<br>
 
 #### Architecture Diagram
![Architecture_Diagram](Lab01-Identity-Foundation/Screenshots/Architecture_Diagram.png)
#### Identity Foundation
* **HR-Source-Config:**  
  ![HR-Source-Config](Lab01-Identity-Foundation/Screenshots/HR-Source-Config.png)
* **Aggregation-Success:**  
  ![Aggregation-Success](Lab01-Identity-Foundation/Screenshots/Aggregation-Success.png)
* **Identity-Cubes-List:**  
  ![Identity-Cubes-List](Lab01-Identity-Foundation/Screenshots/Identity-Cubes-List.png)
* **Asha-Cube-Detail:**  
  ![Asha-Cube-Detail](Lab01-Identity-Foundation/Screenshots/Asha-Cube-Detail.png)
* **Mover-Test-Ravi-Before (Department: Finance):**  
  ![Mover-Test-Ravi-Before](Lab01-Identity-Foundation/Screenshots/Mover-Test-Ravi-Before.png)
* **Mover-Test-Ravi-After (Department: IT):**  
  ![Mover-Test-Ravi-After](Lab01-Identity-Foundation/Screenshots/Mover-Test-Ravi-After.png)
* **Leaver-Test-Contractor-Before (Status: Active):**  
  ![Leaver-Test-Contractor-Before](Lab01-Identity-Foundation/Screenshots/Leaver-Test-Contractor-Before.png)
* **Leaver-Test-Contractor-After (Status: Terminated):**  
  ![Leaver-Test-Contractor-After](Lab01-Identity-Foundation/Screenshots/Leaver-Test-Contractor-After.png)
  
</details>

---
**[↑ Back to Lab Execution Status](#lab-execution-status)**

<a id="lab-2-SAML-SSO-Integration"></a>
### Lab 2: RBAC and Entitlements
**Key Learnings and Takeaways:**
* A Role is a bundle, not a single permission: An entitlement is one access — like one group or one app. A Role groups those entitlements together. Instead of granting 3 separate items, you grant 1 Role and the user gets all 3.
* Assign access by Department, not by individual: In a real company you can't manage people one by one. So you make a rule: Finance gets Finance-Base, IT gets IT-Base. When a new person joins, their department decides their access for them. It scales.
* A move is two actions, not one: When Ravi moved from Finance to IT, giving him IT-Base was only half the job.
You also have to remove Finance-Base. If you skip the removal, he keeps old access he no longer needs — and that's exactly how SoD violations and audit findings happen.

<details>
<summary>🖼️ <b>Click Here to View Lab 2 Diagrams and Screenshots >></b></summary>

<br>

#### Architecture Diagram
![Architecture Diagram](Lab02-RBAC-Entitlements/Screenshots/Architecture_Diagram.png)

* **Finance-Role:**  
  ![Finance-Role](Lab02-RBAC-Entitlements/Screenshots/Finance-Role.png)
* **IT-Role:**  
  ![IT-Role](Lab02-RBAC-Entitlements/Screenshots/IT-Role.png)
* **Ravi-Roles:**  
  ![Ravi-Roles](Lab02-RBAC-Entitlements/Screenshots/Ravi-Roles.png)
* **Asha-Roles:**  
  ![Asha-Roles](Lab02-RBAC-Entitlements/Screenshots/Asha-Roles.png)
* **Maya-Roles:**  
  ![Maya-Roles](Lab02-RBAC-Entitlements/Screenshots/Maya-Roles.png)
* **Temp-Roles:**  
  ![Temp-Roles](Lab02-RBAC-Entitlements/Screenshots/Temp-Roles.png)
</details>

---
**[↑ Back to Lab Execution Status](#lab-execution-status)**
<a id="lab-3-MFA-Policy"></a>
### Lab 3: SoD and Policy Violations

**Key Learnings and Takeaways:**
* Don't let one person do both jobs: Asha could make a payment and approve it herself. That's how fraud happens. SoD says no.
* A violation is a warning, not just an error: When the policy check found Asha, it was not punishing her. It was flagging a risky setup before it turned into real fraud. Violations show where to look.
* Find it, fix it, prove it: SoD sets the rule. The violation proves the rule works. Removing the extra access and getting a clean re-check closes the loop.

<details>
<summary>🖼️ <b>Click Here to View Lab 3 Diagrams and Screenshots >></b></summary>

<br>

#### Architecture Diagram
![Architecture Diagram](Lab03-SoD-Policy-Violations/Screenshots/Architecture-Diagram.png)

* **Entitlements-Created:**  
  ![Entitlements-Created](Lab03-SoD-Policy-Violations/Screenshots/Entitlements-Created.png)
* **SoD-Policy-List:**  
  ![SoD-Policy-List](Lab03-SoD-Policy-Violations/Screenshots/SoD-Policy-List.png)
* **SoD-Policy:**  
  ![SoD-Policy](Lab03-SoD-Policy-Violations/Screenshots/SoD-Policy.png)
* **Asha-Violation-Found:**  
  ![Asha-Violation-Found](Lab03-SoD-Policy-Violations/Screenshots/Asha-Violation-Found.png)
* **Asha-Violation-Fixed:**  
  ![Asha-Violation-Fixed](Lab03-SoD-Policy-Violations/Screenshots/Asha-Violation-Fixed.png)

</details>

---
**[↑ Back to Lab Execution Status](#lab-execution-status)**

<a id="lab-4-JML-Lifecycle"></a>
### Lab 4: Access Certification and Requests
**Key Learnings and Takeaways:**
* A review is just a check-up: Every few months, a manager looks at who has what access and asks: “Do they still need this?”
If yes — approve. If no — revoke. Simple as that.
* Leavers must lose access fast: The Contractor was already terminated in Lab 1, but still had IT access left.
The review caught it, and we revoked it. If no one checks, old access just sits there — and that’s how breaches happen.
* Access should be asked for, not assumed: Asha didn’t just get Finance-Reports-Read. She asked for it, her manager approved it, then it was granted. That one paper trail — who asked, who approved, when — is what auditors love.

<details>
<summary>🖼️ <b>Click Here to View Lab 4 Diagrams and Screenshots >></b></summary>

<br>

#### Architecture Diagram
![Architecture Diagram](Lab04-Access-Certification-And-Requests/Screenshots/Architecture-Diagram.png)

* **Identity-Warehouse-Managers:**  
  ![Identity-Warehouse-Managers](Lab04-Access-Certification-And-Requests/Screenshots/Identity-Warehouse-Managers.png)  

* **Certification-Campaign:**  
 ![Certification-Campaign](Lab04-Access-Certification-And-Requests/Screenshots/Certification-Campaign.png)  

* **Manager-Decision:**  
  ![Manager-Decision](Lab04-Access-Certification-And-Requests/Screenshots/Manager-Decision.png)
  
* **Contractor-Revoked-Zero-ActiveRoles-And-ZeroEntitlements:**  
  ![Contractor-Revoked-Zero-ActiveRoles-And-ZeroEntitlements](Lab04-Access-Certification-And-Requests/Screenshots/Contractor-Revoked-Zero-ActiveRoles-And-ZeroEntitlements.png)

* **Access-Request-Approved:**  
  ![Access-Request-Approved](Lab04-Access-Certification-And-Requests/Screenshots/Access-Request-Approved.png)

</details>

---
**[↑ Back to Lab Execution Status](#lab-execution-status)**

## 📊 Project Metrics
Scope: Lab-scale demo with 4 fictional identities - built to demonstrate the full IGA lifecycle, not production scale.
| Metric | Count |
| --- | --- |
| Identities Managed | 4 |
| Roles Created | 2 |
| Entitlements Created | 5+ |
| SoD Policies | 1 |
| Violations Found | 1 |
| Violations Remediated | 1 |
| Certification Campaigns | 1 |
| Access Requests Approved | 1 |

## 🏢 Real-World Enterprise Mapping
| Lab | Enterprise Use Case |
|------|------|
| 👥 Lab 1 | HR Authoritative Source |
| 🔑 Lab 2 | Birthright Access |
| ⚖️ Lab 3 | Compliance Controls |
| ✍️ Lab 4 | Quarterly Access Reviews |

## 🔜 What's Next

**End-to-End IAM Lifecycle** *(Original Project)*
🔁 Connecting HR, Active Directory, Microsoft Entra ID, Okta, and SailPoint IIQ in a single end-to-end identity lifecycle — from onboarding through access certification, audit trail, and failure testing.
> Currently in progress· Target completion: Dec 2026

## 📖 Project Background

An independently designed, hands-on SailPoint IdentityIQ (IIQ) IGA project demonstrating practical identity governance through fictional business scenarios, simulated data, and four hands-on labs.

Built in a personal lab environment for educational and portfolio purposes, not production deployment.
