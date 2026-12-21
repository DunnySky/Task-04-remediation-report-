# REMEDIATION MEMO - Task 04
Project: Simulated Authorized Practice Lab Audit (Fictional - not a real client)
Input: practice-data.csv - 24 events, 6 columns: event_id, asset, service, severity, event_type, decision
Author: Security Analyst Intern

## 1. Executive Summary
The practice data has no consistent decision rule. The same inputs produce opposite decisions, which is unsafe. I propose one deterministic, defensive rule, re-decide all 24 events, and validate it with 3+ test cases.

## 2. Findings from Practice Data
- Total: 24 events, no missing values, no duplicate event_id
- Assets: LAB-02 (10), LAB-01 (8), LAB-03 (6)
- Severity: low (10), high (10), medium (4)
- Original decision: review (12), allow (7), deny (5)

Critical finding - Inconsistency:
- EVENT-0001: LAB-02, Installation, low, access_denied -> allow
- EVENT-0002: LAB-02, Installation, low, access_denied -> deny
Same asset/service/severity/event_type, opposite decision. Same pattern exists for high severity: high events were allow (2), deny (2), review (6).

## 3. Assumptions
1. Data is synthetic / fictional practice data only.
2. No credentials or personal data involved.
3. decision means: allow = permit, deny = block, review = hold for analyst.
4. Defensive principle: when in doubt, do NOT allow. Prefer deny for dangerous changes, review for uncertain cases.
5. No other context (user, time, IP) was supplied, so rule uses only severity + event_type.

## 4. Proposed Remediation Rule (Deterministic)
Apply in order, first match wins:
- R1: If severity = high AND event_type = configuration_change -> deny
- R2: If severity = high AND event_type != configuration_change -> review
- R3: If severity = medium -> review
- R4: If severity = low AND event_type = access_denied -> review
- R5: If severity = low AND event_type != access_denied -> allow
This removes all ambiguity. Every future event gets exactly one decision.

## 5. Remediation Actions (Prioritized)
P1 - Immediate (Defensive):
1. Replace ad-hoc decisions with R1-R5 above.
2. Block all high + configuration_change by default. Require change ticket + approval to allow.
P2 - Short-term:
3. Queue all review cases to analyst within 1 business day, with evidence: event_id, asset, severity, event_type.
4. Alert on 3+ access_denied on same asset in 1 hour - treat as brute-force / probing.
P3 - Preventive:
5. Log every decision with rule ID (R1-R5) so it is auditable.
6. Retest weekly with new synthetic data.

## 6. Validation Evidence - 3 Cases
Case 1 - Conflict resolved
Test: EVENT-0001 vs EVENT-0002 (identical inputs)
Expected: Both get same decision under R4 -> review
Observed: EVENT-0001: allow -> review, EVENT-0002: deny -> review
Evidence: Re-applied R1-R5 to CSV, both now review. Inconsistency removed.

Case 2 - Unsafe allow fixed
Test: EVENT-0022 - LAB-02, Installation, high, configuration_change, original allow
Expected: R1 -> deny
Observed: deny
Evidence: High-risk change no longer auto-allowed. Requires approval.

Case 3 - High login not auto-allowed
Test: EVENT-0004 - LAB-02, Consultation, high, login, original allow
Expected: R2 -> review
Observed: review
Evidence: High-severity login is held for analyst check, not auto-allowed.

Extra case:
Test: EVENT-0016 - LAB-01, Installation, low, configuration_change, original deny
Expected: R5 -> allow
Observed: allow - Rule correctly relaxes low-risk case, proving it is not just "deny everything."

## 7. Original-to-Output Workflow (Reproducibility)
1. Input: practice-data.csv (original, untouched)
2. Copy to practice-data_remediated.csv
3. Add columns: remediated_decision, rule_applied, change_flag
4. Apply R1-R5 in order
5. Validate: check no duplicate decisions for identical inputs, count decisions, run 3 cases above
6. Output: This memo + README.md + remediated CSV
Setup: Local / sandbox only. No real accounts. Tool: spreadsheet or Python pandas, or manual application of R1-R5. No credentials used.

## 8. Limitations
- Rule uses only severity + event_type because no user/IP/time data was provided.
- review queue needs human capacity - if queue grows, add auto-deny after 24h for high cases.
- Synthetic data (24 rows) is small - retest on larger data before production use.

## 9. Retest Evidence Required for Closure
Retest passes if:
- [ ] All identical inputs get identical decisions
- [ ] 0 high + configuration_change = allow
- [ ] All review cases have an analyst note within 1 day
- [ ] Remediated CSV + this memo are stored together
