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
- **Week 3:** Authentication, session, access-control, API, and business-logic findings and PoC evidence are in the report. It includes a consolidated API test register and an IDOR/BOLA evidence matrix. The [Postman collection](Week%203%20-%20Authentication%20Access%20Control%20and%20API/Week%203%20API%20checks.postman_collection.json) contains the two read-only baseline requests from page 60. Set the two base URLs, `productId`, and the current `sessionCookie` locally before running it. Keep the cookie out of GitHub. The register covers all ten observations.
- **Week 4:** The final report includes the executive summary, conceptual attack-chain diagram, remediation plan, retest checklist, and practical evidence screenshots. The demo screenshots are on page 15. Retesting remains pending because no fixed, remediated environment was supplied.

## Notes for reviewers

- The Burp project contains expired training-lab session values. The project folder README describes their scope and validation.
- The supplied files contain reports and evidence, without application source code or a remediated deployment. A genuine retest requires one of those external inputs.
