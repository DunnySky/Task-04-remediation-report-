Task 04 - Remediation Report
Simulated Authorized Practice Lab Audit

1. What is this?
This is a Remediation Memo for a fictional / practice lab audit.
It fixes inconsistent security decisions found in the practice data
by applying one clear, defensive rule.

It is NOT a real client report. No real systems were touched.

 2. Files in this submission
- `README.md` - This file. How to reproduce the work.
- `Remediation_Memo_Task04.md` - The full remediation report / memo
- `practice-data.csv` - Original input file (24 events, untouched)
- `practice-data_remediated.csv` - Output file with new decisions

3. Input
File: `practice-data.csv`
- 24 events, 6 columns: `event_id, asset, service, severity, event_type, decision`
- No missing values, no duplicate event_id
- Assets: LAB-02 (10), LAB-01 (8), LAB-03 (6)
- Severity: low (10), high (10), medium (4)
- Original decision: review (12), allow (7), deny (5)

 4. Main Problem Found
Same inputs gave opposite decisions.
Example:
- EVENT-0001: LAB-02, Installation, low, access_denied -> allow
- EVENT-0002: LAB-02, Installation, low, access_denied -> deny

This is unsafe. A reviewer cannot predict what will happen.

 5. Remediation Rule - R1 to R5
Apply in order. First match wins.

- R1: If severity = high AND event_type = configuration_change -> deny
Meaning: Serious attempt to change system settings = Block it now.
- R2: If severity = high AND event_type != configuration_change -> review
Meaning: Serious but not a settings change = Hold for analyst.
- R



