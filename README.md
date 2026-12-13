# Hospital-IAM-Lab

Simulated Hospital Management Access Personal Lab: Entra ID, ServiceNow

# Screenshots of Entra ID Interface Scenarios 

## 1. Access management (Entra ID)

I built a small fake hospital in Microsoft Entra ID to practice managing who has access to what. It has 30+ made-up staff (nurses, doctors, registration, billing, pharmacy, lab, IT) and 12 groups, one for each job type. I created the users from a CSV file instead of one at a time, then added everyone to the right group.
  
**All 12 security groups**

<img width="1608" height="969" alt="Entra_Allgroups" src="https://github.com/user-attachments/assets/6d4f7105-1700-433f-bbce-199d20ba54f1" />

**All users in the lab**

<img width="131" height="472" alt="All_Users" src="https://github.com/user-attachments/assets/260635b1-f506-40d6-a490-1bdbb411bccb" />

**RN-ED group members**

<img width="1305" height="766" alt="Entra_Rnemeregency_Department_Members" src="https://github.com/user-attachments/assets/f365a2a5-0a86-4694-b68b-83a276c824b0" />

**Registration group members**

<img width="1341" height="758" alt="Entra_Registration_Members" src="https://github.com/user-attachments/assets/bbcb8e2e-d19d-425a-b0a1-05a866882c65" />

### New hire

I created a new nurse and added her to the ED nurses group.

**New hire: nurse added to RN-ED**

<img width="1074" height="800" alt="NewHire_Nurse" src="https://github.com/user-attachments/assets/1e4b7ce4-d2ec-4b6b-b847-659a6c1ee436" />

### Role change

A nurse moved from the ED to the outpatient clinic. I took her out of the old group, added her to the new one, and changed her department.

**Role change: before**
<img width="1305" height="766" alt="Entra_Rnemeregency_Department_Members" src="https://github.com/user-attachments/assets/28944580-d3f5-423b-8154-7a19de15f802" />
<img width="1072" height="697" alt="RNED_Nurse_Department_Change_Before" src="https://github.com/user-attachments/assets/7de6b8cd-9cf0-47b6-bb19-a8bb278a011f" />

**Role change: after**

<img width="1084" height="736" alt="EntraRNED_Nurse_Removing_Access" src="https://github.com/user-attachments/assets/ba1aceeb-fa82-472b-b272-1a3f3de097d8" />

<img width="1088" height="762" alt="EntraNurse_Department_Change_After" src="https://github.com/user-attachments/assets/b2ebea54-123d-4428-b9a8-5a165e5b4650" />

### Termination

When someone leaves, I revoke their sessions, disable the account, and remove them from their group. I disabled the account instead of deleting it, since companies keep records for audits.

**Termination: before**

<img width="1341" height="758" alt="Entra_Registration_Members" src="https://github.com/user-attachments/assets/ce6398ae-bf0e-4483-a9cb-688366bd2e2c" />
<img width="1380" height="710" alt="Entra_Termination_Groups" src="https://github.com/user-attachments/assets/1a76f5a8-0f9f-4e2b-961f-9bd2d506d94e" />
<img width="1079" height="727" alt="Entra_RemovingEmployee_Registration_Group" src="https://github.com/user-attachments/assets/34cfd4a0-b6b0-42e8-b953-a4b735f10588" />

**Revoking all sessions**

<img width="979" height="249" alt="Revoking_Sessions" src="https://github.com/user-attachments/assets/80eb7e83-cbc3-441f-997a-7c6c77c0094a" />

**Termination: after**

<img width="1091" height="732" alt="Entra_Termination_Groups_After" src="https://github.com/user-attachments/assets/14132063-1a89-4b5a-b466-1ccb0ae37cca" />
<img width="947" height="729" alt="Entra_Disabaling_Account" src="https://github.com/user-attachments/assets/e45a4284-edd6-44d4-923c-8079b678b1b6" />

## 2. Role-based access (RBAC)

I set up access by job role. People get what they need through a group, and nobody gets more than their job requires.

- Every person is in a group that matches their job (nurses, billing, pharmacy, lab, etc)
- I gave the Helpdesk Administrator role to one IT person so they can reset passwords. Nobody else has an admin role
- I wrote out what each of the 12 roles should and shouldn't be able to do.

These are all scenario-based roles that I based on research. I can't configure Epic, so these are the permissions I'd plan for each role, not ones I actually enforced.

#### RN-ED:
Can look up patients in the emergency department, write chart notes, and enter orders. Can't see billing info or charts for patients they aren't treating.

#### RN-Inpatient:
Can chart and enter orders for patients on their inpatient unit. Can't see billing info.

#### RN-Ambulatory:
Can chart and see patients for the outpatient clinic. Can't see billing info or inpatient charts.

#### MD-Hospitalist:
Can open full patient charts, enter orders, and handle discharges for hospital patients. Can't edit billing accounts.

#### MD-Surgery:
Can open full charts, enter orders, and schedule operating room time. Can't edit billing accounts.

#### MD-PrimaryCare:
Can open full charts, enter orders, and make referrals for their clinic patients. Can't edit billing accounts.

#### Registration:
Can enter patient demographics (name, address, insurance) and book appointments. Can't read clinical notes or enter orders.

#### Billing:
Can work with accounts, claims, and payments. Can't read clinical notes or enter orders.

#### Pharmacy:
Can see medication orders, verify them, and record dispensing. Can't see billing data.

#### Lab:
Can see lab orders, enter results, and release them. Can't edit billing or read notes that have nothing to do with lab work.

#### Privacy-Compliance:
Can read audit logs and review who accessed what. Can't edit patient records or enter orders.

#### IT-Support:
Can reset passwords and work tickets. Can't open patient charts or clinical notes.
  
<img width="912" height="680" alt="Entra_IT" src="https://github.com/user-attachments/assets/0ecf5093-3a3e-46dc-94ca-a0c7961cbb4b" />
<img width="865" height="972" alt="Entra_IT_GivingRoles" src="https://github.com/user-attachments/assets/5e238d9a-ac84-4175-a307-6a331fcad50a" />
<img width="1326" height="954" alt="Entra_Employee_Role_After" src="https://github.com/user-attachments/assets/57086e9f-fb51-4062-9097-e05394a40de4" />

## 3. Ticket triage (ServiceNow)

I used a free ServiceNow developer instance to practice working on support tickets.

**Incident list with my ticket on top**

<img width="1289" height="96" alt="Screenshot 2026-12-13 at 12 05 28 PM" src="https://github.com/user-attachments/assets/3b2c7bad-1d0f-4fb2-a151-b81563cea722" />

**Password lockout ticket**

Scenario: An ER nurse was locked out of her account. I verified who she was first, set the priority, kept notes on each step, and resolved it with a note saying what fixed it.

<img width="1378" height="808" alt="ServiceNow_Nurse_Ticket" src="https://github.com/user-attachments/assets/2076fcf7-ff10-428c-a11c-431084d96c72" />
<img width="1680" height="1050" alt="Screenshot 2026-12-13 at 11 53 53 AM" src="https://github.com/user-attachments/assets/08af69ba-1e29-40a2-a6a1-d0a24954f8cb" />

**Escalated ticket with assignment group and handoff note**

Scenario: A billing user could see clinical notes, which they shouldn't. I checked that he was only in the Billing group, couldn't fix the security setup myself, so I assigned the ticket to another team with notes.

<img width="1354" height="809" alt="ServiceNow_Billing" src="https://github.com/user-attachments/assets/7ffe94dc-f44a-4152-8f78-e5842edafcbb" />





