# Multi-Framework Compliance Evidence Tracker

A free, practical tracker for **MSPs** and **internal IT teams** that need to show, quarter after quarter, what was scanned, what was fixed, what was retested, and what was formally accepted.

The tracker lists common vulnerability management and security operations evidence items and maps each one to the frameworks clients, auditors, and leadership most often ask about. Every row has a place for the owner, the artifact, the last verified date, and the retest status, so a folder of scan reports becomes an organized evidence record.

## What's Included

- **[`compliance-evidence-tracker.csv`](./compliance-evidence-tracker.csv)**: 15 evidence rows covering asset inventory, internal credentialed scans, external perimeter scans, web application scans, end-of-life software, remediation verification, inconclusive retests, risk acceptance, patching, configuration baselines, post-change rescans, QBR reports, shared scan reports, and supplier evidence. Each row maps to the five frameworks below and includes fillable fields marked with brackets, such as `[Owner Name]`, `[Link to PDF/HTML report]`, and `[YYYY-MM-DD]`.
- **[`evidence-collection-guide.md`](./evidence-collection-guide.md)**: A step-by-step quarterly workflow for scoping scans, separating verified fixes from inconclusive retests and documented exceptions, naming and archiving evidence, and rolling the results into a client or leadership QBR.

## Frameworks Covered

The tracker maps evidence to these five frameworks:

| Framework | What the mapping points to |
| --- | --- |
| **CIS Controls v8** | Safeguards in Control 1 (Enterprise Asset Inventory), Control 2 (Software Inventory), Control 4 (Secure Configuration), Control 7 (Continuous Vulnerability Management), and Control 15 (Service Provider Management). |
| **NIST CSF 2.0** | Subcategories under ID.AM (Asset Management), ID.RA (Risk Assessment), PR.PS (Platform Security), GV.RM (Risk Management Strategy), GV.OV (Oversight), and GV.SC (Supply Chain Risk Management). |
| **PCI DSS 4.0.1** | Requirements covering configuration standards, vulnerability identification and patching, internal and external vulnerability scans, scope inventory, and third-party service provider monitoring. |
| **ISO/IEC 27001:2022 Annex A** | Controls including A.5.9 (Inventory of information and other associated assets), A.8.8 (Management of technical vulnerabilities), A.8.9 (Configuration management), A.8.19 (Installation of software on operational systems), A.8.32 (Change management), A.5.22 (Monitoring, review and change management of supplier services), and A.5.36 (Compliance with policies, rules and standards). |
| **NIS2** | Article 21(2) measures, mainly (e) vulnerability handling and disclosure, plus (a), (d), (f), and (i) where relevant. |

> **Scope note:** These templates organize supporting vulnerability and remediation evidence for security reviews and audit preparation, and are designed to be adapted to your environment and framework scope (for example, PCI DSS external scans use Approved Scanning Vendor (ASV) reports alongside your internal evidence).

## How to Use

### Excel

1. Open Excel and go to **Data > From Text/CSV**, then select `compliance-evidence-tracker.csv`.
2. Set the delimiter to comma and the file origin to UTF-8, then load it.
3. Turn on filters, freeze the header row, and fill in the bracketed fields.

### Google Sheets

1. Create a new sheet and go to **File > Import > Upload**, then select the CSV.
2. Choose **Replace current sheet** and the comma separator.
3. Optionally add data validation to the **Retest Status** column using the values `Open`, `Verified`, `Inconclusive`, and `Accepted`.

### Notion

1. Create a new database (table view) and use **Merge with CSV** or import the CSV.
2. Set **Retest Status** and **Cadence** as Select properties, and **Last Verified Date** as a Date property.
3. Add a board view grouped by **Retest Status** to see what still needs follow-up.

### Each quarter

1. Copy the tracker (or duplicate the sheet/tab) so each quarter keeps its own snapshot.
2. Update scope, owners, artifact links, and last verified dates as scans and retests finish.
3. Set each row's retest status honestly: **Verified** only when a retest confirms the fix.
4. Use the completed tracker as the evidence index for your quarterly review or audit request.

## Supporting Quarterly Reviews and Audits

- **Quarterly reviews (QBRs):** The tracker shows which evidence exists, who owns it, and whether fixes were verified, inconclusive, or accepted. Pair it with the [MSP Security QBR Template](https://github.com/camachosystems/msp-security-qbr-template) to turn those results into a client-ready report.
- **Audits and assessments:** When someone asks for proof of recurring scanning or remediation, the tracker works as an index that points to the dated reports and sign-offs you kept.

## About ExposureSpan

This tracker is maintained by the team behind **[ExposureSpan](https://exposurespan.com)**, a self-hosted vulnerability assessment and compliance reporting platform for MSPs and internal IT teams. ExposureSpan runs credentialed and uncredentialed scans of internal networks, external targets, and web applications on Windows, Linux, and macOS hosts, using outbound-only workers. The core runs on Windows and Linux. Scanners run on Windows, Linux, and macOS 13 or later, on Intel and Apple silicon. It maps findings to 12 compliance frameworks (CIS Controls v8, NIST CSF 2.0, ISO/IEC 27001:2022 Annex A, NIST SP 800-53 Rev. 5, PCI DSS 4.0.1, HIPAA Security Rule, FTC Safeguards Rule, NIST SP 800-171 Rev. 2 / CMMC Level 2, NIST SP 800-171 Rev. 3, NIS2, Cyber Essentials, and Essential Eight) as supporting evidence. It produces branded PDF/HTML reports in English and Spanish, generates quarterly QBR PDFs automatically, and lets MSPs share results with multiple clients through a portal, all on flat subscription pricing with no per-asset fees.

## License

MIT. Free to use, modify, and share with clients.

---

<sub>Maintained by [ExposureSpan](https://exposurespan.com). Companion resource: [MSP Security QBR Template](https://github.com/camachosystems/msp-security-qbr-template).</sub>
