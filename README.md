# Identity and Access Management Assessment and Improvement Plan
**Organisation:** Baobab Components (Pvt) Ltd (fictional) | **Status:** proposed controls, not yet implemented

## 1. Executive summary
A review of five ERP accounts found one former employee’s account still active and used after departure, and three roles holding conflicting duties. These results point to weaknesses in how access is governed, not only in five accounts: no evident leaver trigger, roles that were not checked for conflicts and no demonstrated periodic review. Root causes remain to be confirmed through interviews and records.

The company should, in order: disable the leaver account and investigate its use; remove conflicting permissions; introduce approved job roles and a joiner, mover and leaver workflow; protect privileged access with multi-factor authentication (MFA) and independent logging; and review access on a fixed cycle.

## 2. Objectives and scope
Access should be **authorised**, **limited** to the job, **attributable** to one person, **removed** when no longer needed and **evidenced** so that it can be audited.

In scope: employees, contractors, vendors, service accounts, the ERP, email, directory and remote access. Out of scope: physical access design and network architecture. Only the ERP data was examined; all other areas are design recommendations.

## 3. Current state
| Area | What the evidence shows | What must still be established |
|---|---|---|
| Leavers | U04 active 92 days after leaving, last login 43 days after leaving | Whether HR notified IT; what was accessed |
| Segregation of duties | SOD01, SOD02 and SOD04 breached | Whether transactions exploited the conflicts |
| Privileged access | IT Admin can manage users and post journals | Who else has super user rights; log protection |
| Joiners, movers, reviews | Not tested | Procedures, approvals and tickets |
| Authentication | Not tested | MFA coverage and password settings |

## 4. Governance and accountability
| Activity | Accountable | Carries out | Consulted |
|---|---|---|---|
| IAM policy | Senior management | IT manager | HR, Finance, internal audit, data protection officer |
| Role design | Process owner (for example, Finance Manager) | IT | Internal audit |
| Access approval | Line manager and system owner | IT | Process owner |
| Joiner, mover, leaver notices | HR manager | HR | Line manager |
| Access review | System owner | Line managers | IT supplies the reports |
| Privileged activity review | Finance Director or internal audit | Independent reviewer | IT |

The person requesting access must not approve it, and no administrator may approve or review their own access.

## 5. Access model
Each job has a **predefined set of permissions** (role-based access control), owned by the business and applied by IT. Access is denied unless approved.

| Job role | Standard ERP permissions | Must never be combined with |
|---|---|---|
| Finance Officer | approve_payment, post_journals | create_supplier, record_goods_received |
| Procurement Officer | raise_po | approve_po |
| Stores Clerk | record_goods_received | approve_payment |
| HR Officer | edit_employee_records | payment approval |
| IT Administrator | manage_users | any financial transaction |

Supplier creation and purchase order approval must be given to named people who do not hold the conflicting permission. Each role is re-approved yearly. Where a small team cannot separate duties, the exception needs a named owner, a compensating review, evidence and an expiry date.

## 6. Identity lifecycle
Time limits below are proposed targets.

### 6.1 Joiners
HR raises a request before the start date; the manager approves the standard role; IT checks for conflicts and creates a unique account. Another user’s account is never copied. Credentials are delivered securely, MFA is enrolled and the acceptable use policy is acknowledged before access to data.

### 6.2 Movers
HR notifies IT of the effective date. The new manager approves the new role and IT removes the old one the same day. A handover that needs old access is treated as temporary access.

### 6.3 Temporary access
A prioritised help desk ticket records requester, reason, permissions, approver, start and end date. The system should expire access automatically; where it cannot, a dated task is assigned. The ticket closes only when removal has been verified. Open tickets are reviewed weekly.

### 6.4 Leavers
The manager notifies HR, and HR notifies IT. For urgent dismissals HR contacts IT directly.

- Disable directory, ERP, email, VPN and cloud accounts by the end of the last working day, or immediately on dismissal.
- End active sessions and revoke tokens, remote access and MFA devices.
- Transfer ownership of files, mailboxes, approvals and scheduled jobs.
- Recover laptops, phones, access cards and other IT resources against the asset register.
- Remove a personal computer from the domain and clear company accounts and data, leaving personal files.
- Change shared or service passwords the person knew.
- Keep the disabled account and logs for the approved retention period.

### 6.5 Contractors and vendors
Each has a named sponsor, individual account, MFA and an expiry date tied to the contract. Vendor support access is switched on only when needed and monitored.

## 7. Authentication
- Require MFA for all privileged, remote, email and finance access, preferring phishing-resistant methods such as security keys or passkeys.
- Following NIST SP 800-63B-4, require at least 15 characters where a password is the only factor and at least 8 where it is part of MFA.
- Block common and compromised passwords, allow long passphrases and password managers, and drop forced periodic changes and composition rules. Change passwords when compromise is suspected.
- Verify identity before any password or MFA reset, since the help desk is a target for impersonation.

## 8. Privileged and non-human accounts
- Grant super user rights only where duties require them; not every IT employee needs them.
- Give administrators a named privileged account separate from their daily account. Prohibit shared use.
- Prefer time-limited elevation with a ticket over permanent rights.
- The IT account must not make a user’s change or perform a user’s task, even where its permissions allow it. The user is guided and performs it. Technical actions only IT can perform, such as resets and installations, are ticketed, and IT never asks for a user’s password.
- Keep emergency (“break glass”) accounts sealed, alert on every use and review each use within one working day.
- List every service account with an owner and purpose, block interactive login where possible and protect its secrets.

## 9. Logging and monitoring
Record who, which account, which workstation, date and time, action, old and new values and result. Synchronise system clocks. Send copies to a separate store that IT users cannot modify, delete or hide from, and keep them for a defined period.

Alert on: login by a leaver or dormant account; new privileged accounts; permission changes outside a ticket; use of emergency accounts; repeated failed logins; logging being disabled; and one user creating a supplier and paying it. Someone independent of IT reviews privileged activity monthly, with urgent alerts handled the same day.

## 10. Access reviews
Review privileged and finance access monthly and other access quarterly. For each account, the reviewer confirms: the person is still engaged; the role matches the job; old and temporary access is gone; there are no conflicts; any account unused for 60 days is still needed; and privileged rights remain necessary. Decisions are recorded as keep, change or remove. IT actions removals within five working days, urgent cases immediately, and the reviewer verifies them.

## 11. Risk register
Scored as likelihood (1 to 5) multiplied by impact (1 to 5): 15 or more is High, 8 to 14 Medium. Scores are professional judgement on limited data.

| ID | Risk | L | I | Score | Owner | Treatment |
|---|---|---|---|---|---|---|
| R1 | Leaver account misused | 5 | 4 | 20 High | HR manager, IT manager | Sections 6.4, 9 |
| R2 | False supplier created and paid | 3 | 5 | 15 High | Finance Director | Sections 5, 10 |
| R3 | Administrator alters records unnoticed | 3 | 5 | 15 High | IT manager | Sections 8, 9 |
| R4 | Unnecessary or inflated purchases | 3 | 4 | 12 Medium | Procurement head | Section 5 |
| R5 | Stolen password gives access (not tested) | 3 | 5 | 15 High | IT manager | Section 7 |

## 12. How an auditor would test the controls
| Control | Test | Evidence | Target |
|---|---|---|---|
| Joiner approval | Sample new accounts and match to approvals | Tickets, role list | All approved |
| Mover removal | Compare job changes with current roles | HR list, access export | Old access removed same day |
| Leaver disablement | Match all leavers to accounts and logins | HR list, logs | No login after departure |
| Temporary access | Compare end dates with live permissions | Tickets, access export | None overdue |
| SoD | Run the rule pairs across all users, including users with several roles | Role and user exports | No unapproved conflict |
| MFA | List accounts without MFA | Configuration report | Full coverage of section 7 |
| Access review | Re-check a sample of decisions | Signed review, tickets | On time and actioned |

## 13. Implementation plan
| When | Actions | Done when |
|---|---|---|
| First week | Disable U04, preserve logs, investigate; restrict U05 journals | Actions evidenced |
| First month | Fix conflicts; inventory all accounts; MFA for privileged and remote users | Every account has an owner |
| One to three months | Approve role matrix and policy; launch ticketed lifecycle; first review | Workflow in use |
| Three to six months | Central logging and alerts; automate HR triggers; test controls | Test results reported |

## 14. Legal considerations
Zimbabwe’s Cyber and Data Protection Act [Chapter 12:07] requires data controllers to protect personal data (section 18) and to notify POTRAZ, the Data Protection Authority, within 24 hours of a security breach (section 19). SI 155 of 2024 adds further duties. U04’s access to employee records should therefore be escalated at once to the data protection officer to assess whether it is a notifiable breach. This is not legal advice.

## 15. Limitations
The organisation is fictional and the sample is five synthetic accounts. No interviews, live configuration, logs or transactions were examined. Proposed time limits and review frequencies must be agreed against the organisation’s risk and resources.

## References
- [NIST SP 800-53 Revision 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf): AC-2, AC-5, AC-6, AU-9
- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b/authenticators): authentication
- ISO/IEC 27001:2022 Annex A: 5.3, 5.11, 5.15 to 5.18, 8.2, 8.5, 8.15, 8.16
- [Cyber and Data Protection Act](https://zimlii.org/akn/zw/act/2021/5/eng@2022-03-11/source)
