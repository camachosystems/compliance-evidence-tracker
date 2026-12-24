# Evidence Collection Guide

A practical quarterly workflow for **MSPs** and **internal IT teams** using the [Multi-Framework Compliance Evidence Tracker](./compliance-evidence-tracker.csv).

> These steps help you collect and organize supporting vulnerability and remediation evidence for quarterly reviews and audit preparation.

---

## Quarterly Timeline at a Glance

| When | What to do | Tracker rows to update |
| --- | --- | --- |
| **Week 1: Plan and scope** | Confirm scope, owners, scan windows, and credentials | Asset & External Perimeter Inventory; Vulnerability Management Process |
| **Weeks 2–3: Scan** | Run internal, external, and web application scans; check coverage | Internal Credentialed Scan; External Perimeter Scan; Web Application Scan; End-of-Life Software Review |
| **Weeks 3–8: Remediate** | Fix prioritized findings, apply patches, correct configuration drift | Patch Review; Secure Configuration Baseline Review |
| **Weeks 8–10: Retest** | Rescan to confirm fixes; follow up on inconclusive results | Remediation Verification; Inconclusive Retest Follow-Up; Risk Acceptance |
| **Weeks 11–12: Report and archive** | Build the QBR, share reports, archive the quarter's evidence | Quarterly Security QBR Report; Scan Reports Shared; Supplier Evidence |

Adjust the timing to your own cadence. The order matters more than the exact weeks.

---

## 1. Scope Your Scans

Write down the scope before you scan, and keep that record as evidence.

- **Internal networks:** List the subnets and VLANs in scope. Plan **credentialed** scans wherever possible, because authenticated scans see missing patches and local configuration that unauthenticated scans miss.
- **External perimeter:** List every public IP range, hostname, and domain you are responsible for. External scans are normally **uncredentialed** and show what is exposed to the internet. Compare what you find against your asset inventory and note anything unexpected.
- **Hosts:** Record operating systems and which hosts could not be reached or authenticated. Note any platform your scanning tooling does not cover.
- **Web applications:** List each application and its URLs, including admin portals and staging sites that are reachable from outside.
- **Third-party systems:** Note systems run by suppliers or other providers, and who is responsible for scanning them.

**Coverage check after scanning:** Record how many in-scope targets were scanned, how many authenticated successfully, and which were missed and why. Missed targets are not clean targets.

---

## 2. Separate Verified Fixes, Inconclusive Retests, and Exceptions

This is where evidence is most often questioned, so be strict about the labels.

| Status | Use it when | Evidence to keep |
| --- | --- | --- |
| **Verified** | A retest scanned the target successfully and the finding is no longer present. | The retest report, with the date and the finding that was resolved. |
| **Open** | The finding is still present, or remediation has not been retested yet. | The latest scan report and the remediation ticket or plan. |
| **Inconclusive** | The retest could not confirm the result, for example because the host was offline, authentication failed, or the scan returned an error. | The retest log with the reason and the date of the planned follow-up. |
| **Accepted** | The risk was formally accepted, with approval, instead of being fixed. | A signed exception record with the reason, compensating controls, approver, and expiry or review date. |

Rules of thumb:

- A closed ticket is **not** a verified fix. Only a successful retest makes a finding **Verified**.
- Never report an **Inconclusive** result as fixed. Schedule a follow-up retest and track it until it resolves to Verified or Open.
- Review accepted risks at their review date. An expired exception goes back to **Open**.

---

## 3. Name and Archive Evidence

Use consistent names so anyone can find a file later.

**Suggested naming pattern:**

```
<client-or-org>_<YYYY-QN>_<evidence-type>_<scope>_<YYYY-MM-DD>.<ext>
```

**Examples:**

```
acme_2026-Q4_internal-credentialed-scan_servers_2026-10-14.pdf
acme_2026-Q4_external-perimeter-scan_public-ips_2026-10-15.html
acme_2026-Q4_retest_critical-high_2026-11-20.pdf
acme_2026-Q4_risk-acceptance_finding-1234_2026-11-25.pdf
```

**Suggested folder layout:**

```
evidence/
  acme/
    2026-Q4/
      01-scope/
      02-scans/
      03-remediation-and-retests/
      04-exceptions/
      05-reports-and-qbr/
      compliance-evidence-tracker.csv
```

Archiving tips:

- Keep reports exactly as they were generated or shared, including the date.
- Store one copy of the completed tracker with each quarter's evidence, so the index and the files stay together.
- Record who received each report and when.
- Limit access to evidence folders, since scan reports describe weaknesses in real systems.
- Follow your organization's or client's retention requirements.

---

## 4. Roll Evidence into the Client or Leadership QBR

1. **Filter the tracker** by retest status.
2. **Verified:** Summarize what was fixed and confirmed this quarter.
3. **Open:** List remaining critical and high findings, with owners and target dates.
4. **Inconclusive:** List retests that still need follow-up and when they will run. Be clear that these are not confirmed fixes.
5. **Accepted:** List approved exceptions and their review dates.
6. **Coverage and scope:** Note what was scanned, what was missed, and why.
7. **Next quarter:** Agree on priorities, owners, and scan dates.
8. **Link the evidence:** Point each QBR section to the matching artifact in the archive.

The companion [MSP Security QBR Template](https://github.com/camachosystems/msp-security-qbr-template) provides a report structure for these sections.

---

## 5. Prepare for an Audit or Assessment Request

- Start from the tracker and filter to the framework the reviewer asks about.
- Provide the dated artifacts the tracker links to, not just the tracker itself.
- Include scope and coverage notes, so reviewers can see what was and was not tested.
- Be ready to explain inconclusive results and accepted risks, with their follow-up or review dates.
- Confirm framework-specific requirements, such as PCI DSS ASV external scanning, with your assessor.

---

<sub>Maintained by [ExposureSpan](https://exposurespan.com). Companion resource: [MSP Security QBR Template](https://github.com/camachosystems/msp-security-qbr-template).</sub>
