# Active Directory Lifecycle Automation Lab

## Objective

I built and tested a PowerShell workflow that reads an HR CSV and updates employee accounts in Active Directory. The lab covers three events an IAM analyst handles: provisioning a new hire, updating access after a department transfer, and removing access when an employee leaves. I verified the changes directly in Active Directory and previewed the same feed again to confirm that no further changes were needed.

### Skills Learned

- Translated HR records into Active Directory account and group changes.
- Assigned department access through AD security groups.
- Updated an employee’s existing account during a transfer and removed prior department access.
- Offboarded an employee by disabling the account and removing its managed department group membership.
- Previewed changes before applying them and independently verified the resulting directory state.

### Tools Used

- **Active Directory Domain Services** for employee accounts and department security groups.
- **Windows PowerShell and the ActiveDirectory module** for automation and verification.
- **Windows Server 2022 in UTM** for the domain controller and lab environment.
- **CSV** for the simulated HR feed.

## Steps

### 1. Validate the individual Active Directory operations

Before combining the workflow into one script, I tested each lifecycle event with two accounts in the lab domain.

**Provisioning.** I imported the initial HR CSV, mapped each employee’s department to an AD security group, and used `New-ADUser -WhatIf` to preview account creation. I then created Keshawn Bolt and Cristian Martinez as disabled accounts and verified their Sales and Finance group memberships before setting temporary passwords and enabling the accounts.

<img width="1440" height="900" alt="Screen Shot 2026-11-30 at 3 07 02 PM(1)" src="https://github.com/user-attachments/assets/5939b8f9-cb50-4ffc-a0cf-bf73ac52accd" />
*Figure 1. Both accounts were provisioned with the expected department groups before activation.*

**Transfer.** I moved Keshawn from Sales to Finance. I compared the AD object GUID before and after the change to verify that the same account was retained. I also verified that the account stayed enabled, lost direct Sales group membership, and gained direct Finance group membership.

<img width="1440" height="900" alt="Screen Shot 2026-11-30 at 3 19 51 PM" src="https://github.com/user-attachments/assets/6c30db5f-a0a4-474b-aeb3-c84cd6399c86" />

*Figure 2. The transfer preserved Keshawn’s account and replaced its prior department group membership.*

**Offboarding.** I disabled Cristian’s account and removed it from the Finance group. I queried the account and the group separately to verify that Cristian was disabled and that Keshawn remained a member of Finance.

<img width="1440" height="900" alt="Screen Shot 2026-11-30 at 3 36 04 PM" src="https://github.com/user-attachments/assets/25eb7fcb-9490-4337-ad99-340c53d10abc" />

*Figure 3. Offboarding removed Cristian’s direct Finance membership while preserving Keshawn’s.*

### 2. Build the PowerShell automation

I combined the tested operations into `Sync-RFGUsers.ps1`. The script reads an HR CSV containing employee ID, given name, surname, department, and status. It uses the employee ID to match records to existing AD accounts and compares the HR record with the current directory state.

- **Joiner:** Create the account disabled, assign the department group, prompt for a temporary password, and enable the account.
- **Mover:** Update the existing account’s department and replace its old managed department group membership.
- **Leaver:** Disable the account and remove its managed department group membership.

The script previews planned changes by default and writes changes when run with `-Apply`. During testing, I also verified that an active HR record matched to an existing disabled account returns `NeedsReview`. That gives an administrator a chance to investigate why the account was disabled before restoring access.

### 3. Run the end-to-end test

I used one HR feed to hire Stephanie Scales into HR, transfer Marriah Brown from Sales to Finance, and offboard Calvin Johnson. Before applying the feed, I confirmed that Marriah and Calvin both started as enabled Sales group members and checked the proposed action for each employee.

<img width="1440" height="900" alt="lab1-preview-4-06-12 (1)" src="https://github.com/user-attachments/assets/acc8fedd-658f-498a-af67-98503eb79efb" />

*Figure 4. One HR feed previews the hire, transfer, and offboarding against the verified starting state.*

### 4. Verify the results

All three rows returned `Applied`. I queried Active Directory separately to verify account status, department, and direct membership in the managed groups.

| Employee | Verified outcome |
| --- | --- |
| Stephanie Scales | Enabled in HR with direct membership in `RFG-HR-Users`. |
| Marriah Brown | Remained enabled, moved to Finance, gained direct Finance membership, and lost direct Sales membership. |
| Calvin Johnson | Disabled and removed from the Sales group. |

I previewed the same feed again. All three rows returned `NoChange`, confirming that the script found no further updates to make for those records.

<img width="1440" height="900" alt="Screen Shot 2026-11-30 at 4 09 40 PM(1)" src="https://github.com/user-attachments/assets/189db402-0727-42c6-bb62-1c8dd6ce6a7e" />

*Figure 5. All three changes were applied, independently verified in AD, and returned NoChange on the repeat preview.*
