# Atlantic Enterprise — Microsoft Entra Passkeys & Phishing-Resistant MFA

**Identity Security Implementation Project | FIDO2 · Conditional Access · Microsoft Graph**

Designed and validated a phishing-resistant authentication pilot for privileged identities and selected enterprise applications in a personally operated, simulated Entra ID environment.

| Project | Details |
|---|---|
| **Environment** | Simulated enterprise tenant, not a customer or production deployment |
| **Execution** | 26–27 December 2026 |
| **Milestone 1** | Authentication design, configuration and report-only validation — completed for the documented scenarios |
| **Milestone 2** | Privileged access hardening, emergency recovery and enforcement — planned |
| **Evidence** | 49 original sanitized screenshots, indexed and linked to observed results |

[Architecture](#architecture-snapshot) · [Implementation](#workflow-documentation) · [Results](#validation--testing) · [Troubleshooting](#troubleshooting) · [Readiness](#milestone-2--security-gaps-and-readiness) · [Evidence](EVIDENCE-INDEX.md)

## Project Overview

Atlantic Enterprise models an organization transitioning from conventional MFA to phishing-resistant authentication. The project evaluates passkey enrollment, authentication-method restrictions, role- and application-scoped Conditional Access, and API-based credential inspection without enforcing unvalidated policies.

Security Defaults remained enabled. All six Conditional Access policies in the tenant remained in Report-only during the documented work.

## Why this matters

Password and one-time-code MFA can be phished or relayed through convincing sign-in proxies. FIDO2 uses origin-bound public-key authentication rather than a reusable shared code. A correctly scoped authentication strength helps require acceptable phishing-resistant methods for protected resources.

## Business Context & Objectives

The simulated organization needs to strengthen administrator authentication and selected application access without disrupting users or losing emergency recovery access. The objectives were to:

- Establish a controlled credential-enrollment path using Temporary Access Pass (TAP).
- Evaluate approved authenticator models and distinguish registration policies from sign-in requirements.
- Configure application-specific and privileged-role Conditional Access controls.
- Validate policy scope and authentication outcomes through telemetry and simulation.
- Investigate authorization, consent and registration issues.
- Identify the recovery and baseline prerequisites for enforcement.

## Architecture Snapshot

```mermaid
flowchart TD
    A[Existing hybrid AD and Entra environment] --> E[Microsoft Entra ID]
    U[Pilot user: iOS Authenticator passkey] --> E
    D[Daily admin: existing Windows Hello passkey] --> E
    B[Emergency 01: passkeys registered] --> E
    E --> M[Authentication methods and strengths]
    E --> C[Conditional Access: report-only]
    C --> P[SAML application pilot]
    C --> R[Privileged roles: all resources]
    E --> L[Interactive sign-in and audit logs]
    E --> G[Graph Explorer: delegated reads]
    M --> L
    C --> L
```

The existing hybrid environment is architectural context, not a dependency for these cloud sign-in tests. Emergency 02 credential onboarding remains pending.

## Project Highlights

- One-hour, single-use TAP issued for device-bound passkey enrollment.
- Attested iOS Authenticator passkey verified; existing Windows Hello Entra passkey used for the daily administrator.
- Custom FIDO2 application strength and a separate built-in phishing-resistant MFA strength for administrators.
- Positive and insufficient-strength report-only outcomes observed for the application and admin pilots.
- Four What If identity scenarios; Graph HTTP 403 authorization investigation with successful HTTP 200 readback.
- Recovery-readiness gaps captured before any enforcement.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Entra ID | Identity provider, authentication methods, groups and directory roles |
| FIDO2 / WebAuthn | Phishing-resistant credential authentication |
| Microsoft Authenticator (iOS), Windows Hello | Device-bound passkeys |
| Temporary Access Pass | Bootstrap credential enrollment |
| Conditional Access / authentication strengths | Policy design and report-only evaluation |
| Microsoft Entra SAML Toolkit | Working SAML SSO test resource |
| Microsoft Graph / Graph Explorer | Delegated credential verification and consent troubleshooting |
| What If, sign-in logs and audit logs | Scope simulation, telemetry and registration investigation |

## Project Scope

| Setting | Application pilot | Administrator pilot |
|---|---|---|
| Policy | CA-Pilot-Passkey-Apps | CA-Admins-PhishingResistant-MFA |
| Included | Pilot group (two users) | Two selected directory roles |
| Excluded | Emergency access group | Emergency access group |
| Resources | Local SAML test app and Microsoft Entra SAML Toolkit | All resources |
| Strength | Custom FIDO2-only strength; iOS Authenticator restriction entered and reviewed | Built-in phishing-resistant MFA |
| State | Report-only | Report-only |

The intended admin roles are Global Administrator and Hybrid Identity Administrator. The policy capture confirms two roles selected, not the expanded names. Only the SAML Toolkit was reachable for application sign-in validation. Full production enforcement, AWS/Office 365 testing, CBA/PKI deployment, new Windows Hello for Business provisioning, PIM and automation deployment are outside Milestone 1.

## Getting Started

Use an isolated tenant, authorized administrator access, appropriate Entra licensing, test identities, and compatible Windows/iOS devices. Inventory existing authentication methods, role assignments, Security Defaults, and recovery access before changing any controls.

The [English technical report](TECHNICAL-REPORT.md) contains the complete design, procedural workflow, decisions, incident history and readiness register.

## Workflow Documentation

### 1. Enrollment and authenticator policy

A one-hour, single-use TAP was issued and used for credential enrollment. The policy-level TAP setting was retained; this does not mean all TAPs in the tenant were single-use.

![One-time TAP issuance controls](screenshots/05-tap-issuance.png)

The pilot received a device-bound, attestation-required passkey profile. The later profile-edit capture shows Microsoft Authenticator for iOS selected with specific AAGUID targeting and Allow behavior.

![Later passkey profile edit: iOS authenticator allow configuration](screenshots/47-profile-aaguid-allow.png)

The earlier profile inventory showed no key restrictions. Final persisted settings must be reopened or read back. The broad default profile also remained assigned to all users, so the custom profile alone cannot establish exclusive iOS-only registration.

### 2. Authentication strength and application policy

The custom FIDO2 strength was configured with the intended approved iOS authenticator model:

- [Advanced options: public authenticator model AAGUID](screenshots/48-strength-aaguid-advanced.png)
- [Strength creation review](screenshots/49-strength-review-ios.png)
- [Created strength inventory](screenshots/07-authentication-strength.png)

![Custom authentication strength review — Microsoft Authenticator (iOS)](screenshots/49-strength-review-ios.png)

![App pilot grant control and custom strength](screenshots/09-app-grant.png)

The advanced-options entry and creation review support the intended model restriction. The final saved advanced options still require readback. The application policy references the custom strength and remains Report-only.

### 3. Privileged access policy and emergency exclusions

The daily administrator's existing Windows Hello Entra passkey was reused. The privileged-role policy requires the built-in phishing-resistant MFA strength in Report-only, across all resources.

![Privileged access policy — required authentication strength](screenshots/34-admin-grant.png)

![Emergency access exclusion group](screenshots/35-admin-exclusion.png)

Two emergency accounts were prepared. Emergency 01 authenticated using a device-bound passkey; Emergency 02 did not complete credential enrollment. Neither account had the permanent Global Administrator role needed for actual privileged recovery.

```mermaid
flowchart LR
    T[Single-use TAP] --> K[Register passkey]
    K --> S[Sign in]
    S --> C[Conditional Access report-only evaluation]
    C -->|Requirement met| OK[Report-only: Success]
    C -->|Additional interaction needed| NO[Report-only: User action required]
    OK --> L[Sign-in logs]
    NO --> L
```

## Validation & Testing

| Scenario | Observed evidence |
|---|---|
| Pilot passkey sign-in to SAML Toolkit | [Report-only: Success](screenshots/14-app-positive.png) |
| Pilot insufficient-strength sign-in | [Standard MFA policy: Report-only Success; custom strength: User action required](screenshots/15-app-insufficient.png) |
| Administrator passkey sign-in | [Device-bound passkey succeeded](screenshots/44-admin-positive-auth.png); [related policy event: Report-only Success](screenshots/43-admin-positive-policy.png) |
| Administrator insufficient-strength sign-in | [Report-only: User action required](screenshots/45-admin-insufficient-policy.png) |
| What If — administrator | [One relevant applicable policy](screenshots/38-whatif-admin.png) |
| What If — pilot user | [Two pilot policies; no admin policy](screenshots/39-whatif-pilot.png) |
| What If — Emergency 01 | [Zero policies for selected scenario](screenshots/40-whatif-emergency01.png) |
| What If — Emergency 02 | [Zero policies for selected scenario](screenshots/41-whatif-emergency02.png) |
| Microsoft Graph credential read | [HTTP 200: attested, device-bound iOS credential](screenshots/22-graph-fido2-200.png) |

**Application pilot — sufficient authentication**

![App policy report-only success](screenshots/14-app-positive.png)

**Application pilot — insufficient authentication strength**

![App policy user action required](screenshots/15-app-insufficient.png)

The pilot's password-and-one-time-code method is documented in the test notes; the screenshot captures the policy evaluation. Standard MFA met the simulated requirement, while the custom strength would have required additional action. No application was blocked by these report-only policies.

**Administrator pilot — sufficient vs. insufficient strength**

![Admin policy report-only success](screenshots/43-admin-positive-policy.png)

![Admin policy report-only user action required](screenshots/45-admin-insufficient-policy.png)

The insufficient-strength administrator event shows previously satisfied MFA, not the exact initial method. What If simulates whether policies match the supplied inputs; actual sign-in evidence shows how the report-only policies evaluated. Neither independently proves enforced access control.

## Troubleshooting

| Incident | Investigation and action | Status |
|---|---|---|
| Graph user-read HTTP 403 | Verified signed-in context; added required delegated user-read scope; confirmed HTTP 200 | Resolved |
| Graph passkey-read HTTP 403 | Authorized passkey-read scope with supported admin role; verified successful credential read | Resolved |
| Organization-wide consent granted unintentionally | Revoked the specific unnecessary grant, verified absence from admin-consent view, used personal consent | Grant removed |
| Emergency passkey registration error | Audit events showed a successful registration; retry produced an additional credential | Investigated; exact cause unconfirmed |
| Successful sign-in with missing authentication details | Reviewed related interactive records and found the explicit passkey step | Resolved for reviewed event |
| Local SAML hostname did not resolve | Pivoted to working SAML Toolkit for validation | Root issue open |
| Azure Cloud Shell subscription blocker | Used Graph Explorer instead | Root issue open |
| Personal Graph consent revocation failed | Recorded error and retained cleanup as follow-up | Open |
| Elevated user-risk policy result | Identified in pilot telemetry; risk investigation remains necessary | Open |

![Graph authorization denied before remediation](screenshots/21-graph-fido2-403.png)

![Graph credential metadata after successful read](screenshots/22-graph-fido2-200.png)

See the [evidence index](EVIDENCE-INDEX.md#graph-investigation-and-consent) for additional screenshots including consent remediation, personal revoke failure and registration audit logs.

## Milestone 2 — Security Gaps and Readiness

Before attempting enforcement:

- [ ] Establish and test two independent cloud-only emergency administrators with appropriate permanent active privileges, separate phishing-resistant credentials and monitored access. Emergency 01 has two passkeys on one phone; Emergency 02 lacks a completed credential and privileged recovery test. CBA/PKI is a planned, separate option for Emergency 02.
- [ ] Confirm emergency exclusions after assigning the relevant roles; the zero-policy What If result is not proof of exclusion because those identities had no matching admin roles. The observed emergency sign-in also predates the admin policy.
- [ ] Reconcile the overlapping default and custom passkey profiles. Verify the final saved AAGUID restrictions at both layers. Provision suitable profile coverage for Windows Hello and emergency credentials and test access before tightening the default profile.
- [ ] Review the intended two-role pilot against Microsoft's recommended administrative role coverage; verify expanded role selections.
- [ ] Investigate high-user-risk telemetry; do not assume a confirmed compromise.
- [ ] Review standing Daily Admin privileges, least privilege, separate privileged identities and eligible/JIT activation through PIM where available.
- [ ] Complete personal Graph consent cleanup; investigate previous local DNS, Cloud Shell and hybrid delta-import issues as separate follow-up tasks.
- [ ] Prepare equivalent Conditional Access baseline protection (all-user MFA, legacy authentication blocking, administrator and management access protections), verify licensing, monitor impact and test rollback before transitioning from Security Defaults.
- [ ] Only when recovery and baseline conditions are met, stage enforcement, run real positive and insufficient-strength sign-in tests, capture outcomes, alert on emergency activity and schedule recovery testing.
- [ ] Extend capability through read-only readiness reporting and later AWS SAML/SCIM, CBA and identity governance exercises.

![Emergency 01 passkey authentication](screenshots/30-emergency01-passkey.png)

![Emergency 02 method inventory — enrollment incomplete](screenshots/24-emergency02-inventory.png)

## Business Impact

This implementation demonstrates how identity teams can evaluate stronger authentication requirements, identify affected identities and resources, troubleshoot authorization failures, and reduce the risk of an unsafe rollout through evidence-based release gates. The benefit is a repeatable validation and risk-management approach; no measured production risk reduction, customer adoption or cost saving is claimed.

## Completion Summary & Lessons Learned

**Milestone 1: completed for the documented report-only scenarios. Milestone 2: planned; not yet production-ready.**

- Passkey registration and mandatory use are separate controls.
- Multiple profiles can overlap; a stricter profile alone does not guarantee exclusive registration.
- Policy applicability, authentication strength evaluation and enforcement are distinct.
- Emergency authentication success is not the same as successful privileged recovery.
- Delegated permission scope and who grants consent must both be checked.
- A safer implementation documents unresolved problems and stops before unsafe changes.

## Recruiter Snapshot

**Skills demonstrated:** Microsoft Entra ID, FIDO2/passkeys, Temporary Access Pass, authentication strengths, Conditional Access, SAML integration, Microsoft Graph permissions, consent governance, sign-in and audit telemetry, troubleshooting and staged identity security change planning.

**Portfolio achievement:** Designed, configured and validated a phishing-resistant authentication pilot in a simulated enterprise tenant, comparing application- and administrator-scoped report-only outcomes, inspecting device-bound credentials, remediating authorization and consent issues, and defining recovery and enforcement readiness criteria.

## Evidence & Documentation

- [Detailed English technical report](TECHNICAL-REPORT.md)
- [All 49 sanitized screenshot records](EVIDENCE-INDEX.md)

The screenshots are authentic portal captures cropped or permanently masked. Raw account data, tenant identifiers, request and credential identifiers, network information, secrets and QR codes are not included. Public authenticator model AAGUIDs are not user-specific identifiers. The selection includes pre-save configuration and review captures; do not treat them as post-save verification. Review sanitized files before external publication.

## References

- [Identity Frontline — Passkeys in Microsoft Entra ID: Phishing-Resistant MFA, End to End](https://identityfrontline.com/blog-post-6.html) — educational reference for the initial project approach, adapted to this simulated environment.
- [Microsoft Learn — Enable passkeys (FIDO2)](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2)
- [Microsoft Learn — Custom authentication strengths and advanced options](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strength-advanced-options)
- [Microsoft Learn — Temporary Access Pass](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-temporary-access-pass)
- [Microsoft Learn — Require phishing-resistant MFA for administrators](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-admin-phish-resistant-mfa)
- [Microsoft Learn — Report-only mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)
- [Microsoft Learn — Emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [Microsoft Learn — Security Defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Microsoft Graph — List FIDO2 methods](https://learn.microsoft.com/en-us/graph/api/fido2authenticationmethod-list?view=graph-rest-1.0)
