# Citation Index

## Q-CUST-001
Do you enforce phishing-resistant multi-factor authentication for production and administrative access?
- 01_acme-security-program.md:3-3 | Administrative and production systems require phishing-resistant multi-factor authentication using FIDO2 security keys.
- 03_acme-infrastructure-controls.md:4-4 | All production databases use envelope encryption and managed key rotation policies.
- 03_acme-infrastructure-controls.md:3-3 | Privileged access reviews are completed quarterly and require manager attestation and security recertification.

## Q-CUST-002
What is your policy timeline to remediate critical vulnerabilities on internet-facing systems?
- 02_acme-incident-response.md:3-3 | Critical vulnerabilities on internet-facing systems are remediated within 72 hours, with executive escalation at 48 hours.
- 01_acme-security-program.md:4-4 | Privileged access to cloud administration consoles is restricted to role-based groups and reviewed quarterly.
- 02_acme-incident-response.md:6-6 | Security event monitoring is continuous and on-call responders are paged for high severity detections.

## Q-CUST-003
How often do you test your incident response plan and who participates in tabletop exercises?
- 02_acme-incident-response.md:4-4 | The incident response plan is tested at least twice per year through cross-functional tabletop exercises.
- 02_acme-incident-response.md:1-1 | # Incident Response and Vulnerability Management
- 02_acme-incident-response.md:5-5 | Tabletop participants include Security, Engineering, Legal, and Customer Success incident coordinators.

## Q-CUST-004
How do you encrypt customer data at rest and in transit across cloud services?
- 01_acme-security-program.md:5-5 | Customer data is encrypted at rest with AES-256 and encrypted in transit using TLS 1.2 or higher.
- 02_acme-incident-response.md:5-5 | Tabletop participants include Security, Engineering, Legal, and Customer Success incident coordinators.
- 03_acme-infrastructure-controls.md:5-5 | Network traffic between services is protected with mutual TLS in sensitive environments.

## Q-CUST-005
What controls govern privileged access reviews and quarterly recertification?
- 03_acme-infrastructure-controls.md:3-3 | Privileged access reviews are completed quarterly and require manager attestation and security recertification.
- 01_acme-security-program.md:4-4 | Privileged access to cloud administration consoles is restricted to role-based groups and reviewed quarterly.
- 03_acme-infrastructure-controls.md:1-1 | # Infrastructure Controls Addendum

## Q-CUST-006
How do you monitor security events and what is your alert triage SLA?
- 02_acme-incident-response.md:6-6 | Security event monitoring is continuous and on-call responders are paged for high severity detections.
- 03_acme-infrastructure-controls.md:6-6 | Alert triage service levels define acknowledgement within 15 minutes for critical pages and 60 minutes for high alerts.
- 02_acme-incident-response.md:5-5 | Tabletop participants include Security, Engineering, Legal, and Customer Success incident coordinators.
