# DEPI Web Application and API Penetration Test

Project deliverables are grouped by the week in which they were produced. The assessment used authorized PortSwigger Web Security Academy labs.

## Weekly folders

| Folder | Contents |
| --- | --- |
| `Week 1 - Web Fundamentals and Burp Setup` | Week 1 report, Burp Suite project, setup notes, and redacted validation screenshots. |
| `Week 2 - Input-Based Vulnerabilities` | Week 2 report with vulnerability evidence, test inputs, severity estimates, and remediation notes. |
| `Week 3 - Authentication Access Control and API` | Week 3 report with authentication, authorization, API, and business-logic findings. |
| `Week 4 - Chaining Reporting and Retest` | Final report, presentation in PowerPoint and PDF, attack-chain analysis, remediation plan, retest checklist, and practical screenshots. |

The project roadmap is in the repository root.

## Deliverables against the project brief

- **Week 1:** Application mapping, HTTP inventory, authentication/session-flow diagram, test plan, and Burp project are included. The Burp project was reconstructed from fresh instances after the original lab instances expired. See the Burp folder README for details.
- **Week 2:** SQL injection, XSS, CSRF, SSRF, file-upload, and path-traversal findings are documented with evidence, test inputs, severity assessment, and remediation guidance. LFI/RFI received theoretical coverage only. The filtered SSRF attempt was unsuccessful.
- **Week 3:** Authentication, session, access-control, API, and business-logic findings and PoC evidence are in the report. It includes a consolidated API test register and an IDOR/BOLA evidence matrix. No separate importable API request collection was present among the supplied files, so add one only if the instructor expects a Postman or Burp collection file.
- **Week 4:** The final report includes the executive summary, conceptual attack-chain diagram, remediation plan, retest checklist, and practical evidence screenshots. No demo video was included. Retesting remains pending because no fixed, remediated environment was supplied.

## Notes for reviewers

- The Week 4 report says that the Week 1 Burp project was unavailable. That statement reflects the report's earlier state. The project file and validation screenshots are now included in the Week 1 folder.
- The Week 1 Burp project is a fresh reconstruction of the same four labs, since the original lab instances had expired. It does not contain the original session's exact packets.
- The Burp project contains expired training-lab session values. The project folder README describes their scope and validation.

