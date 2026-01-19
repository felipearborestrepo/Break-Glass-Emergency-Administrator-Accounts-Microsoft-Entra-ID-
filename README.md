# 🚨 Break-Glass Emergency Administrator Accounts (Microsoft Entra ID)

<img width="1536" height="1024" alt="ChatGPT Image Jan 19, 2026, 03_55_53 PM" src="https://github.com/user-attachments/assets/72d06d16-b723-4a08-ae25-c781c182ab33" />

## 📘 Overview

This project demonstrates how to design, deploy, and validate **Break-Glass (Emergency Access) Administrator accounts** in Microsoft Entra ID.

Break-glass accounts are critical security controls used to prevent **total tenant lockout** when Conditional Access policies, MFA enforcement, or identity services fail.

In this lab, two emergency Global Administrator accounts were created, secured, excluded from Conditional Access policies, and validated through sign-in and audit logs.

This project reflects **real enterprise identity security architecture** and Microsoft-recommended best practices.

---

## 🎯 Objectives

- Create multiple emergency administrator accounts  
- Assign Global Administrator privileges  
- Protect accounts from Conditional Access lockout  
- Validate emergency access paths  
- Verify security events using audit and sign-in logs  
- Produce portfolio-grade evidence of IAM architecture

---

## 🏗️ Environment

- Platform: Microsoft Azure  
- Identity Provider: Microsoft Entra ID  
- Roles: Global Administrator  
- Security Controls: Conditional Access, Identity Monitoring  
- Accounts: Cloud-only emergency users  

---

## 🧱 PHASE 1 — Emergency Admin Accounts

### ✅ STEP 1 — Create Break-Glass Account #1 and #2(Two accounts ensure tenant recovery if one becomes compromised, locked, or inaccessible.)

Path:  
Microsoft Entra ID → Users → New user → Create new user

Created:
- Name: Emergency Admin 1 and 2 
- Username: bg-admin1@yourtenant.onmicrosoft.com and bg-admin2@yourtenant.onmicrosoft.com
- Password: Auto-generated  
- "Require password change": ❌ Unchecked  

📸 Evidence: User creation confirmation

<img width="827" height="240" alt="1" src="https://github.com/user-attachments/assets/207b16ef-0402-4153-980d-a932083aa12c" />

<img width="1084" height="557" alt="2" src="https://github.com/user-attachments/assets/62867e13-9ea4-4c57-b84b-6a962defcb6a" />

---

### ✅ STEP 2 — Assign Global Administrator role

Path:  
Microsoft Entra ID → Users → bg-admin → Assigned roles → Add assignment

Assigned:
- ✔ Global Administrator

Performed for both emergency accounts.

📸 Evidence: Role assignment page

<img width="685" height="563" alt="3" src="https://github.com/user-attachments/assets/65307c76-3fd7-46ee-b7e4-61dd7d7d786c" />

<img width="680" height="563" alt="4" src="https://github.com/user-attachments/assets/966180c0-1505-4c59-80c3-b3acd400fe53" />

---

### ✅ STEP 3 — Secure credentials

Actions taken:
- Copied passwords at creation  
- Stored credentials securely (offline/password manager)  
- Did NOT sign in immediately  

Security rules:
- ✔ Rarely used  
- ✔ Strongly protected  
- ✔ Emergency-only access  

---

## 🧱 PHASE 2 — Protect Them From Lockout

### ✅ STEP 4 — Create Break-Glass exclusion group

Path:  
Microsoft Entra ID → Groups → New group

Created:
- Name: ENT-BreakGlass-Admins  
- Type: Security  
- Membership: Assigned  

Added members:
- bg-admin1  
- bg-admin2  

📸 Evidence: Group overview + members

<img width="692" height="179" alt="5" src="https://github.com/user-attachments/assets/7ecb23bc-c362-46bc-8880-655c2eca4c83" />

<img width="1076" height="567" alt="6" src="https://github.com/user-attachments/assets/52834fc1-7164-4a4f-8df5-dcdd70c318a6" />

<img width="904" height="542" alt="7" src="https://github.com/user-attachments/assets/b747376d-7102-4589-a059-f53b09fe4472" />

---

### ✅ STEP 5 — Exclude break-glass group from Conditional Access

Path:  
Microsoft Entra ID → Protection → Conditional Access

For EVERY Conditional Access policy:

Assignments → Users → Exclude  
✔ ENT-BreakGlass-Admins  
→ Save policy

This ensures emergency accounts bypass Conditional Access and prevents total tenant lockout.

📸 Evidence: CA policy showing BreakGlass group excluded

<img width="807" height="567" alt="8" src="https://github.com/user-attachments/assets/9ed592df-5314-498c-a102-a32de4547145" />

<img width="711" height="564" alt="9" src="https://github.com/user-attachments/assets/f67dfb0c-08a1-49e1-90b3-f5380765a3cd" />

<img width="687" height="555" alt="10" src="https://github.com/user-attachments/assets/26d8fa1b-52d2-4b2c-ba55-2dba4a3403f7" />

---

## 🧱 PHASE 3 — Validate Emergency Access

### ✅ STEP 6 — Test break-glass login

- Opened private/incognito browser  
- Signed in as bg-admin1  

Confirmed:
- ✔ Successful login  
- ✔ No Conditional Access enforcement  
- ✔ Entra portal accessible  

⚠️ MFA intentionally not enrolled  
⚠️ Account not used for daily administration  

📸 Evidence: Entra portal logged in as break-glass account

<img width="590" height="463" alt="11" src="https://github.com/user-attachments/assets/f1312b7a-550a-498a-82bb-31ef4d199acd" />

<img width="1361" height="609" alt="12" src="https://github.com/user-attachments/assets/1d915332-f19e-4564-9ce2-01d2f7c3b8e9" />

<img width="1361" height="607" alt="13" src="https://github.com/user-attachments/assets/5e744fc1-31dd-437f-8608-3c3df5fbb736" />

---

## 🧱 PHASE 4 — Monitoring & Audit Evidence

### ✅ STEP 7 — Verify sign-in logs

Path:  
Microsoft Entra ID → Monitoring → Sign-in logs  

Filtered:
- User = bg-admin1  

Reviewed:
- Conditional Access tab  
- Result: Not applied / Excluded  

📸 Evidence: Conditional Access evaluation

<img width="1110" height="564" alt="14" src="https://github.com/user-attachments/assets/a2da7339-c73c-4858-a0a1-36360e09b395" />

<img width="1089" height="560" alt="15" src="https://github.com/user-attachments/assets/1034f354-7d4f-4e90-b3ce-d56466123616" />

---

### ✅ STEP 8 — Verify audit logs

Path:  
Microsoft Entra ID → Monitoring → Audit logs  

Filtered activities:
- "Add user"  
- "Add member to role"  

Validated creation and role assignment events.

📸 Evidence: Audit trail

<img width="1094" height="570" alt="16" src="https://github.com/user-attachments/assets/1f5b54d0-5e1c-48ff-83b8-99db93cd2bde" />

<img width="1093" height="561" alt="17" src="https://github.com/user-attachments/assets/913f63ca-acd7-437b-8a3b-1ffd4078ff31" />

---

## 🛡️ Security Value

This project demonstrates:

- Emergency access architecture  
- Conditional Access exclusion design  
- Privileged role protection  
- Tenant recovery planning  
- Identity monitoring and auditing  
- Enterprise IAM best practices

---

## 📂 Evidence Collected

- Emergency accounts created  
- Global Administrator assignments  
- Break-glass exclusion group  
- Conditional Access exclusions  
- Successful emergency login  
- Sign-in log verification  
- Audit log validation  

---

## 🧠 Key Takeaways

- Conditional Access can fully lock a tenant if not designed correctly  
- Break-glass accounts are a required enterprise safeguard  
- At least two emergency accounts should exist  
- Logs must always validate emergency paths  
- IAM design is both technical and architectural
