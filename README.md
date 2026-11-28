# ServiceNow ITSM Implementation: Assignment Groups, Multi-Tier SLAs & Incident Lifecycle

A hands-on ServiceNow ITSM configuration and incident management project demonstrating role-based group setup, Response/Resolution/Priority-1 SLA engineering (including pause/resume and retroactive start rules), and end-to-end incident lifecycle execution.

---

## Project Overview & Objectives
* **Access Control & Team Structure:** Configured the **IT Services Help Desk** assignment group with inherited `itil` role permissions and an 8-member support roster managed by **Amelia Caputo**.
* **SLA Policy Engineering:** Built three `24 x 7` Incident SLAs covering initial response, standard resolution, and critical escalation with retroactive timing and automatic cancellation rules.
* **Incident Execution & Verification:** Validated SLA timers, pause/resume behavior, priority escalation, and resolution documentation across two real-world incident scenarios (`INC0010017` and `INC0010023`).

---

## 1. Assignment Group & Role Configuration
* **Group Name:** `IT Services Help Desk`
* **Manager:** Amelia Caputo
* **Role Assigned:** `itil` (inherited by all 8 group members so Tier 1 analysts can triage, update, and resolve incidents)

| Role Assignment (`itil`) | Group Roster (8 Members) |
| :---: | :---: |
| ![Group Roles](Images/01-group-access/group-roles-itil.png) | ![Group Members](Images/01-group-access/group-members.png) |

---

## 2. SLA Definitions & Business Logic

| SLA Name | Target | Duration | Start Condition | Pause / Resume Condition | Stop Condition | Cancel / Retroactive Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Response SLA** | Response | 30 Mins | `Active = true` AND `State = New` | None (runs continuously until acknowledged) | `State = In Progress` | Standard start |
| **Resolution SLA** | Resolution | 4 Hours | `Active = true` AND `Priority = 3 - Moderate` | Pause: `State = On Hold`<br>Resume: `State != On Hold` | `State = Resolved` | **Retroactive Start** (Created) + **Retroactive Pause**; cancels if start conditions are not met |
| **Priority 1 SLA** | Resolution | 1 Hour | `Active = true` AND `Priority = 1 - Critical` | Pause: `State = On Hold`<br>Resume: `State != On Hold` | `State = Resolved` | **Retroactive Start** (Created) + **Retroactive Pause**; cancels if start conditions are not met |

### Response SLA Configuration (Start / Pause / Stop)
| Start Condition | Pause Condition | Stop Condition |
| :---: | :---: | :---: |
| ![Response SLA Start](Images/02-sla-definitions/response-sla-start.png) | ![Response SLA Pause](Images/02-sla-definitions/response-sla-pause.png) | ![Response SLA Stop](Images/02-sla-definitions/response-sla-stop.png) |

### Resolution SLA Configuration (Start / Pause / Stop)
| Start Condition | Pause Condition | Stop Condition |
| :---: | :---: | :---: |
| ![Resolution SLA Start](Images/02-sla-definitions/resolution-sla-start.png) | ![Resolution SLA Pause](Images/02-sla-definitions/resolution-sla-pause.png) | ![Resolution SLA Stop](Images/02-sla-definitions/resolution-sla-stop.png) |

### Priority 1 SLA Configuration (Start / Pause / Stop)
| Start Condition | Pause Condition | Stop Condition |
| :---: | :---: | :---: |
| ![Priority 1 SLA Start](Images/02-sla-definitions/p1-sla-start.png) | ![Priority 1 SLA Pause](Images/02-sla-definitions/p1-sla-pause.png) | ![Priority 1 SLA Stop](Images/02-sla-definitions/p1-sla-stop.png) |

---

## 3. Incident Walkthrough A: Network Issue & SLA Pause/Resume (`INC0010017`)
* **Issue:** *Laptop connected to Wi-Fi but no internet access* (Caller: Abel Tuter | Priority: `3 - Moderate`)
* **Assigned Analyst:** Alyssa Biasotti (`IT Services Help Desk`)
* **What This Demonstrates:**
  1. **Creation (`New`):** Both `Response SLA` (30m) and `Resolution SLA` (4h) attach automatically.
  2. **Triage (`In Progress`):** `Response SLA` completes in 1 minute upon assignment and state change.
  3. **Customer Dependency (`On Hold - Awaiting Caller`):** `Resolution SLA` automatically enters **Paused** stage (at 6 minutes elapsed) while awaiting caller availability.
  4. **Resolution (`Resolved`):** After troubleshooting DHCP/DNS (`ipconfig /release`, `/renew`, `/flushdns`), `Resolution SLA` resumes and completes in 13 minutes of business elapsed time.

| 1. Created (`New`) | 2. Triaged (`In Progress` - Response SLA Met) |
| :---: | :---: |
| ![INC0010017 New](images/03-incident-inc0010017-network/01-created-new.png) | ![INC0010017 In Progress](images/03-incident-inc0010017-network/02-assigned-in-progress.png) |

| 3. `On Hold` (Resolution SLA Paused) | 4. Resolution Details (`Resolved`) |
| :---: | :---: |
| ![INC0010017 On Hold](images/03-incident-inc0010017-network/03-on-hold-sla-paused.png) | ![INC0010017 Resolution Info](images/03-incident-inc0010017-network/04-resolution-info.png) |

**5. Full Activity Audit Trail & Completed SLAs**
![INC0010017 Activity Notes](images/03-incident-inc0010017-network/05-activity-notes-completed.png)

---

## 4. Incident Walkthrough B: Windows Security Escalation & Retroactive SLA Switch (`INC0010023`)
* **Issue:** *Windows keeps logging out unexpectedly while working* (Caller: Walton Schwallie)
* **Escalation Path:** Alyssa Biasotti (`3 - Moderate`) $\rightarrow$ Amelia Caputo (`1 - Critical`)
* **What This Demonstrates:**
  1. **Initial Triage:** Opened at `3 - Moderate`; `Response SLA` completes in 1 minute while `Resolution SLA` runs.
  2. **Security Escalation (`1 - Critical`):** Investigation reveals an unauthorized external RDP session. Escalating priority to `1 - Critical` automatically **cancels** the `Resolution SLA` (since its `Priority = 3 - Moderate` start condition is no longer met) and **attaches** the `Priority 1 SLA`.
  3. **Retroactive Start Verification:** Because `Retroactive start` is set to `Created`, the new 1-hour `Priority 1 SLA` immediately accounts for the 4 minutes already elapsed since ticket creation (`22:58:13`) rather than resetting the clock.
  4. **Containment & Resolution:** Terminated unauthorized RDP sessions, enforced AD password reset + MFA re-registration, and blocked the external IP at the firewall—completing the `Priority 1 SLA` in 10 minutes total.

| 1. Initial Triage (`3 - Moderate`) | 2. Escalated (`1 - Critical` - SLA Switch) |
| :---: | :---: |
| ![INC0010023 In Progress](Images/04-incident-inc0010023-windows-escalation/01-assigned-in-progress.png) | ![INC0010023 Escalated](Images/04-incident-inc0010023-windows-escalation/02-escalated-p1-sla-switch.png) |

| 3. Resolution Details (`Resolved`) | 4. Full Activity & SLA Audit Trail |
| :---: | :---: |
| ![INC0010023 Resolution](Images/04-incident-inc0010023-windows-escalation/03-resolution-info.png) | ![INC0010023 Notes](Images/04-incident-inc0010023-windows-escalation/04-activity-notes-completed.png) |

---

## Key ServiceNow Skills Demonstrated
* **ITSM Administration:** Assignment groups, `itil` role inheritance, Incident lifecycle management
* **SLA Engine Configuration:** Start/Pause/Resume/Stop/Cancel conditions, `Retroactive start` & `Retroactive pause`, schedule-based timers
* **Incident Triage & Escalation:** Customer communication (`Comments`), internal technical diagnostics (`Work notes`), priority matrix escalation, and root-cause resolution notes