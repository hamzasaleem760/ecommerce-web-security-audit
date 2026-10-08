# Web Application Security Audit & Penetration Testing Report 🛡️

This repository contains the comprehensive security audit, vulnerability assessment, and remediation engineering strategy conducted on an e-commerce web application.The objective of this assessment was to uncover critical structural flaws affecting data confidentiality, integrity, and availability.

## 📊 Summary of Findings
The audit revealed several high-impact security vulnerabilities indicating a critical lack of server-side validation and secure coding practices. 

| Vulnerability ID | Vulnerability Name | Severity | CWE ID |
| :--- | :--- | :--- | :--- |
| **V-01** | Privilege Escalation via Cookie Manipulation |🔴 Critical | CWE-565  |
| **V-02** | Payment Bypass via Parameter Tampering  |🔴 Critical  | CWE-472|
| **V-03** | Use of Hard-coded Credentials in Source Code |🔴 Critical |CWE-798  |
| **V-04** | Stored Cross-Site Scripting (XSS) in Messaging |🟠 High | CWE-79|
| **V-05** | Insecure Direct Object Reference (IDOR) in Inbox |🟠 High | CWE-639|
| **V-06** | Sensitive Information Disclosure (Verbose Error Handling) | 🟡 Medium | CWE-209 |

---

## 🔍 Detailed Technical Analysis & Exploitation Proofs

### V-01: Privilege Escalation via Cookie Manipulation (CWE-565)
**Description:** The application relies on a plaintext, client-side cookie called `login` to determine user authorization levels without any backend session validation.
**Exploitation:** By intercepting the session and modifying the cookie value from `chef` to `admin` using browser developer tools, an attacker instantly bypasses authentication to achieve full administrator privileges.
**Remediation:** Implement cryptographically secure server-side session management (e.g., `$_SESSION` in PHP) tied to random, unpredictable session tokens verified against a database.

### V-02: Payment Bypass via Parameter Tampering (CWE-472)
**Description:** The payment system handles logic entirely through insecure URL GET parameters (`action2=payer, numero, montant`) without back-end verification from a payment processor.
**Exploitation:** Attackers can craft and execute specific URL requests directly in the browser to instantly mark targeted invoices as "Paid" without transferring real funds.
**Remediation:** Transition payment collection workflows to asynchronous server-side verification architectures (e.g., Stripe/PayPal Webhooks).

### V-04: Stored Cross-Site Scripting (XSS) (CWE-79)
* **Description:** Input fields inside the internal messaging tool do not perform payload sanitization before saving records to the database.
  **Exploitation:** Injecting `<script>alert(document.cookie);</script>` executes malicious scripts in the browser session of any user or administrator reading the message, leading to session hijacking.
  **Remediation:** Enforce strict contextual output encoding by parsing user-generated data through functions like `htmlspecialchars()` before rendering content.

### V-05: Insecure Direct Object Reference (IDOR) (CWE-639)
**Description:** Private inboxes are fetched purely through mutable URL routing parameters (`id_user`) without access control validation.
**Exploitation:** Manipulating integer parameters (e.g., modifying `id_user=8` to `11`) allows unauthenticated users to read private communications belonging to other platform accounts.
**Remediation:** Build robust Access Control Lists (ACLs) to validate that the resource owner's ID strictly matches the current authenticated session token.

---

## 🏁 Conclusion & Strategic Recommendations
The identified flaws pose an immediate threat to application confidentiality, transactional integrity, and data privacy.It is strongly recommended that this platform be pulled from public migration pipelines until a complete secure code review is performed and all Critical/High flaws are neutralized.
