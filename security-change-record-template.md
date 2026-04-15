# Security Change Record Template

> Developed during the Alura internship as part of the security documentation library. Use to document and track security-relevant changes to systems, configurations, or processes.

---

## Change Metadata

| Field | Value |
|---|---|
| Change ID | CR-[YYYY]-[NNN] |
| Change Title | [Brief descriptive title] |
| Requested By | [Name / Role] |
| Approved By | [Name / Role] |
| Implementation Date | YYYY-MM-DD |
| Change Type | Standard / Emergency / Routine |
| Status | Pending Approval / Approved / Implemented / Verified / Closed |

---

## 1. Change Description

*What is changing? Describe the change in plain language.*

---

## 2. Justification

*Why is this change being made? Reference the driving document (vulnerability report, implementation plan, audit finding, business requirement).*

- Driving document: [Reference ID]
- Business justification: *[Brief explanation]*

---

## 3. Systems & Components Affected

| System / Component | Environment | Change Description |
|---|---|---|
| [Name] | Production / Staging / Dev | [What changes] |

---

## 4. Security Impact Assessment

### 4.1 Security Benefit
*What security improvement does this change deliver?*

### 4.2 Potential Security Risk
*Does this change introduce any new risk? If so, how is it mitigated?*

### 4.3 Compliance Impact
*Does this change affect any compliance requirements or controls?*

---

## 5. Implementation Details

### 5.1 Pre-Change Checklist
- [ ] Change has been tested in a non-production environment
- [ ] Rollback plan is documented and tested
- [ ] Relevant stakeholders have been notified
- [ ] Backup / snapshot taken (if applicable)
- [ ] Maintenance window scheduled (if applicable)

### 5.2 Implementation Steps
1. [Step 1]
2. [Step 2]
3. [Step 3]

### 5.3 Rollback Steps
*If the change needs to be reversed:*
1. [Rollback step 1]
2. [Rollback step 2]

---

## 6. Testing & Verification

### 6.1 Post-Implementation Tests
| Test | Expected Result | Actual Result | Pass / Fail |
|---|---|---|---|
| [Test description] | [Expected] | [Actual] | |

### 6.2 Verified By
| Field | Value |
|---|---|
| Verified By | [Name / Role] |
| Verification Date | YYYY-MM-DD |

---

## 7. Change Log

| Date | Author | Update |
|---|---|---|
| YYYY-MM-DD | [Name] | Change record created |
| YYYY-MM-DD | [Name] | [Status update] |
| YYYY-MM-DD | [Name] | Change implemented |
| YYYY-MM-DD | [Name] | Verification complete — record closed |

---

*Template developed as part of the Alura security documentation library · [Alura Internship Portfolio](../README.md)*
