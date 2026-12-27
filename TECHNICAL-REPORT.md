# Atlantic Enterprise — Technical Implementation Report

**Microsoft Entra ID | FIDO2 Passkeys | Conditional Access | Microsoft Graph**

[Back to project overview](README.md) · [Evidence register](EVIDENCE-INDEX.md)

**Project execution:** 26–27 December 2026  
**Milestone 1:** Authentication design, configuration and report-only validation — completed for the documented scenarios  
**Milestone 2:** Privileged access hardening, emergency recovery and enforcement — planned

[Architecture](#architecture-snapshot) · [Implementation](#workflow-documentation) · [Validation](#validation--testing) · [Troubleshooting](#troubleshooting-and-remediation) · [Readiness](#security-gaps-and-production-readiness) · [Screenshot register](EVIDENCE-INDEX.md)

## Project Overview

Atlantic Enterprise is an identity security implementation project that simulates an enterprise transition toward phishing-resistant authentication for privileged identities and selected applications. Building on an existing hybrid AD/Entra environment, the project delivers a controlled authentication design, credential onboarding, role- and group-based Conditional Access (CA), telemetry-backed validation, and delegated Microsoft Graph authorization troubleshooting.

**Environment disclosure:** Personally operated simulated enterprise tenant; not a live customer or production deployment. Security Defaults remained active; none of the six CA policies was enforced.

## Why this matters

An ordinary password and one-time code can be susceptible to credential phishing. FIDO2 uses a public/private key pair and binds the authentication ceremony to the legitimate relying party. A device-bound passkey remains on its authenticator; a biometric or PIN verifies the user locally. A policy requiring phishing-resistant authentication strength helps ensure that an acceptable method is used for covered sign-ins.

## Business Context

Atlantic Enterprise needs to protect administrative access and gradually introduce strong authentication for employees while preserving recovery access. The design uses a small pilot, report-only evaluation, existing devices, and a staged rollout instead of a disruptive tenant-wide cutover.

## Objectives

- Bootstrap passkey enrollment through a short-lived, one-time Temporary Access Pass (TAP).
- Inspect device-bound passkeys and distinguish registration policy from authentication strength.
- Design app-specific and privileged-role Conditional Access policies.
- Validate expected policy scope with What If and actual sign-in logs.
- Read passkey metadata via Microsoft Graph and investigate authorization failures.
- Identify emergency access and consent-management gaps before enforcement.

## Architecture Snapshot

```mermaid
flowchart TD
    A[Existing hybrid AD and Entra environment] --> E[Microsoft Entra ID]
    P[Pilot user: iOS Authenticator passkey] --> E
    D[Daily admin: Windows Hello platform passkey] --> E
    B[Emergency 01: iOS passkey; Emergency 02: deferred] --> E
    E --> M[Authentication methods and strengths]
    E --> C[Conditional Access: report-only]
    C --> S[SAML Toolkit pilot application]
    C --> R[All resources: admin policy scope]
    E --> L[Interactive sign-in and audit logs]
    E --> G[Graph Explorer: delegated read]
    M --> L
    C --> L
```

The hybrid directory is existing context, not a dependency for these cloud authentication tests. No local SAML service availability is implied by the diagram.

## Project Highlights

| Component | Implemented or observed |
|---|---|
| Pilot registration | Device-bound, attested Microsoft Authenticator passkey on iOS |
| Bootstrap | Single-use TAP with one-hour validity; used successfully |
| Registration profile | Device-bound, attestation required, iOS Authenticator allow configuration captured; persisted restriction to be rechecked; targeted pilot group |
| Application strength | Custom FIDO2-only strength: iOS authenticator restriction entered and reviewed; strength created; persisted advanced options to be rechecked |
| Admin strength | Built-in Phishing-resistant MFA; all resources; selected administrative roles |
| Emergency design | Two cloud-only accounts in exclusion group; only first account tested for authentication |
| Evidence | Registration/audit logs, What If, interactive sign-ins, report-only results and Graph readback |
| API | Graph Explorer; scoped delegated reads; authorization and consent troubleshooting |

**Important:** The broad default passkey profile was retained. The early profile inventory (Evidence 01) shows key restrictions disabled at that point in the workflow. A later configuration capture (Evidence 47) shows the iOS allow list selected; a fresh saved-state readback is still required. Registration through that profile remains possible; the targeted custom profile does not itself enforce an exclusive allowlist. The custom authentication strength is a separate sign-in control.

## Technology Stack

| Technology | Role in the project |
|---|---|
| Microsoft Entra ID | Cloud identity provider, users, groups, privileged role inventory and Security Defaults |
| Active Directory Domain Services / Entra Connect V2 | Existing hybrid directory architecture; earlier synchronization issue remains outside this workstream |
| FIDO2 / WebAuthn | Device-bound public-key authentication |
| Microsoft Authenticator (iOS) | Pilot and Emergency 01 passkey authenticator |
| Windows Hello platform credential | Existing daily-admin device-bound passkey |
| Temporary Access Pass | Time-limited credential enrollment bootstrap |
| Conditional Access / authentication strengths | Application- and role-scoped evaluation in Report-only |
| Microsoft Entra SAML Toolkit | Working SAML SSO test integration |
| Microsoft Graph / Graph Explorer | Delegated API-based credential inspection and consent troubleshooting |
| Sign-in logs, audit logs, What If | Evidence collection, policy simulation and troubleshooting |

## Project Scope

| Control | Project configuration |
|---|---|
| Passkey policy | Existing default profile enabled for all users; device-bound and synced allowed, no enforced attestation |
| Custom passkey profile | Pilot group (two users), device-bound, attestation required; iOS AAGUID allow configuration captured; saved restriction verification pending |
| TAP | Existing all-user policy retained; policy default lifetime 1 hour, minimum 1 hour, maximum 8 hours, length 8; individual issued TAP set one-time use |
| App pilot CA | Pilot group included, emergency group excluded, local SAML app and Microsoft Entra SAML Toolkit targeted, custom strength, Report-only |
| Admin CA | Selected directory roles (intended: Global Administrator and Hybrid Identity Administrator), emergency group excluded, all resources, built-in phishing-resistant strength, Report-only |
| Other CA policies | Legacy auth blocking, pilot MFA, high user risk, medium/high sign-in risk; all Report-only |

The daily admin had active direct Global Administrator and Hybrid Identity Administrator role assignments. The policy UI showed two roles selected; the expanded role names were not separately captured.

Out of scope: production enforcement, all-user MFA replacement baseline, actual legacy protocol blocking, live risk remediation, full privileged recovery, WHfB device provisioning, certificate-based authentication (CBA), AWS federation/provisioning, and automation deployment.

## Getting Started

Use an isolated test tenant with appropriate licenses, test accounts and authorized administrative access. Verify current P1/P2 entitlements and eligibility before beginning; subscription and trial availability can change. Reuse a supported Windows PC and iOS Authenticator; no new hardware was purchased for this pilot.

1. Inventory existing authentication policies, roles, Security Defaults and emergency recovery options.
2. Create assigned security groups for the pilot and emergency account exclusions.
3. Define an attested FIDO2 profile and verify compatible authenticator models. Keep a safe enrollment path.
4. Issue a time-limited, one-time TAP to the pilot user. Register the passkey on the phone, then test in a fresh browser.
5. Create a custom authentication strength and an app-specific report-only policy.
6. Use a working SAML test application; validate the actual app sign-in, not just a simulation.
7. Verify the daily admin's existing device-bound credential and configure the role-based report-only policy.
8. Review What If, sign-in logs and audit logs. Compare acceptable and insufficient authentication.
9. Optionally inspect passkey metadata through Graph using authorized delegated permissions; review and remove unnecessary grants.
10. Stop before enforcement until the recovery and baseline readiness gates are complete.

For the project overview and available evidence, see [README.md](README.md) and [EVIDENCE-INDEX.md](EVIDENCE-INDEX.md).

## Workflow Documentation

The screenshots in this document are authentic portal captures from the project, cropped or irreversibly masked for publication. The [complete evidence index](EVIDENCE-INDEX.md) contains additional configuration, validation and troubleshooting screenshots.

**Registration design — default and custom passkey profiles**

![Registration profile configuration](screenshots/01-passkey-profiles.png)

**Authenticator restriction — later profile edit**

![Later profile edit with specific AAGUID and Allow enabled](screenshots/47-profile-aaguid-allow.png)

Attestation and device-bound selection are visible, as is Microsoft Authenticator for iOS in the allow list. This capture records the edited configuration, not a post-save readback. The earlier inventory reflects the earlier unrestricted configuration.

**Targeted pilot assignment**

![Pilot group profile assignment](screenshots/02-passkey-targeting.png)

**TAP bootstrap configuration and safe enrollment**

![TAP issuance controls](screenshots/05-tap-issuance.png)

**Custom application authentication strength**

![FIDO2 advanced options with approved model AAGUID](screenshots/48-strength-aaguid-advanced.png)

The AAGUID shown is the public identifier for an authenticator model, not an individual credential identifier or secret.

![Custom authentication strength review](screenshots/49-strength-review-ios.png)

![Custom authentication strength creation](screenshots/07-authentication-strength.png)

The entered AAGUID and review confirm the intended iOS scope; the strengths list confirms creation. The persisted advanced options must be reopened or read back before enforcement.

![Application authentication strength grant control](screenshots/09-app-grant.png)

**Privileged access controls — phishing-resistant MFA**

![Privileged policy configuration](screenshots/34-admin-grant.png)

**Emergency access exclusion**

![Emergency exclusion group](screenshots/35-admin-exclusion.png)


### Enrollment and authentication

```mermaid
flowchart LR
    T[One-time TAP] --> U[User verifies identity]
    U --> K[Register device-bound passkey]
    K --> V[Local biometric or PIN]
    V --> F[FIDO2 sign-in]
    F --> CA[Evaluate authentication strength]
    CA --> LOG[Record report-only outcome]
```

### Policy design

- App pilot: custom strength limited to an approved iOS FIDO2 model; two selected resources.
- Privileged users: built-in phishing-resistant MFA strength; directory roles; all resources.
- Emergency group explicitly excluded from these policies.
- No additional sign-in conditions or session controls configured for either new policy.

There were six CA policies, all in Report-only. Security Defaults remained active throughout. A report-only result is evidence of evaluation, not an enforced rejection or extra authentication challenge.

## Validation & Testing

### Actual evidence

| Test | Evidence observed | Interpretation |
|---|---|---|
| Pilot iOS registration and sign-in | Registered device-bound attested passkey; successful passkey authentication | Enrollment and authentication verified |
| Toolkit app positive | Working SAML Toolkit SSO and app pilot Report-only: Success | Approved credential satisfied simulated policy |
| Toolkit app negative | Password + OTP; app pilot User action required while standard MFA succeeded | Standard MFA insufficient for custom strength in this test |
| Daily admin positive | Passkey (device-bound), true, user approved; related sign-in Report-only: Success | Credential and simulated admin control validated across related records |
| Daily admin negative evaluation | Previously satisfied MFA; Report-only: User action required | Additional action would be needed; exact password/TOTP sequence not visible in final event |
| Emergency 01 | Device-bound passkey, true, user approved; earlier existing policies Not applied | Authentication verified, not admin recovery |
| Emergency 02 | No usable credential established; CBA deferred | Not ready for recovery |
| Graph metadata | HTTP 200, one attested device-bound iOS credential returned | API read verified; null last-used field did not negate sign-in evidence |

**Positive application test:** approved credential satisfied the report-only policy.

![Positive application policy outcome](screenshots/14-app-positive.png)

**Insufficient-strength application test:** standard MFA succeeded, but the app policy would require additional action.

![Insufficient application policy outcome](screenshots/15-app-insufficient.png)

**Privileged credential and policy evidence:** the daily admin's passkey step succeeded and a related event met the simulated policy.

![Admin sign-in authentication details](screenshots/44-admin-positive-auth.png)

![Admin positive report-only outcome](screenshots/43-admin-positive-policy.png)

**Insufficient-strength admin evaluation:** the control would need user action. This event alone does not prove password plus TOTP.

![Admin insufficient-strength policy outcome](screenshots/45-admin-insufficient-policy.png)

### Admin What If tests

| Identity | Expected | Observed |
|---|---|---|
| Daily admin | Admin policy applies | 1 relevant policy |
| Pilot employee | Admin policy does not apply | 2 existing pilot policies; no admin policy |
| Emergency 01 | Admin policy does not apply | 0 applicable policies |
| Emergency 02 | Admin policy does not apply | 0 applicable policies |

These simulation results concern the selected test resource and inputs. The emergency accounts had no assigned directory roles; non-application is therefore not isolated proof that group exclusion alone works. Actual recovery and exclusions across all relevant enforced policies remain to be tested.

![Daily administrator What If](screenshots/38-whatif-admin.png)

The remaining three simulations and non-application rationale are indexed in [Evidence — scope validation](EVIDENCE-INDEX.md#scope-and-administrator-validation).

### Troubleshooting and remediation

| Incident | Action / outcome |
|---|---|
| Local SAML ACS hostname resolution failure | Pivoted to an existing working SAML Toolkit app; local service unresolved |
| Cloud Shell: no valid subscriptions found | Used Graph Explorer; subscription issue not diagnosed |
| Graph user read HTTP 403 | Added authorized delegated user-read scope; HTTP 200 |
| Graph passkey read HTTP 403 | Authorized passkey-read scope and supported admin role; HTTP 200 |
| Accidental organization-wide User.ReadBasic.All consent | Revoked only that grant and verified it was absent from admin consent view; personal consent used afterward |
| Personal Graph consent revoke failed twice | Error captured; cleanup remains open; sign-out is not revocation |
| Emergency registration error | Audit logs showed successful credential registration before and after retry; two credentials remained, exact failure cause unconfirmed |
| Empty authentication-details records | Reviewed earlier interactive events and found explicit successful passkey step |
| High-user-risk report-only result | User action required was observed in an earlier pilot sign-in; not proof of compromise; investigation pending |

**Graph authorization investigation:** HTTP 403 was captured before remediation; passkey metadata was later returned by the successful request.

![Graph authorization denied](screenshots/21-graph-fido2-403.png)

![Graph passkey response excerpt](screenshots/22-graph-fido2-200.png)

**Emergency access readiness:** Emergency 01 authentication succeeded, but Emergency 02 still lacks a usable credential. Neither account is certified as a privileged recovery mechanism.

![Emergency 01 passkey evidence](screenshots/30-emergency01-passkey.png)

![Emergency 02 method inventory](screenshots/24-emergency02-inventory.png)

## Security Gaps and Production Readiness

The following items are tracked as open controls or technical debt rather than silently marked complete.

| Priority | Finding | Required verification / exit criterion |
|---|---|---|
| P0 | Emergency accounts have no Global Administrator assignment; only Emergency 01 authentication verified | Establish two cloud-only emergency admins with permanent active privileges, independent phishing-resistant credentials, tested privileged recovery, and restricted-policy exclusions |
| P0 | Emergency 02 CBA deferred | Complete the planned CBA/PKI design, credential issuance, secure storage, authentication and recovery tests; document dependencies |
| P0 | Default profile overlaps with the stricter pilot profile | Reconcile profile assignments and inspect the actual allowed methods; review final saved AAGUID settings at both registration and strength layers |
| P0 | Security Defaults still active; no CA enforcement | Verify licensing and equivalent broad baseline controls, validate exclusions and rollback, then migrate under controlled change; do not disable Security Defaults early |
| P0 | Elevated user-risk evaluation observed | Review identity-risk detections, risk history and sign-in context; establish cause and appropriate remediation without presuming account compromise |
| P1 | Admin coverage limited to two selected roles | Reopen role selection, document exact names, review Microsoft’s recommended privileged-role coverage and existing assignments |
| P1 | Daily administrator has standing privileged access | Review least privilege, separate administrative identities and PIM eligibility/activation where appropriate; emergency accounts are the deliberate permanent-active exception |
| P1 | Report-only insufficient-strength outcomes observed | Once recovery and baseline gates pass, test actual step-up behavior through fresh sessions and representative resources; capture enforced results |
| P1 | Graph personal consent cleanup failed | Verify delegated grants and complete authorized revocation; confirm the remaining permissions are required |
| P1 | Emergency monitoring and recovery cadence not implemented | Alert on emergency account use and role/credential changes; establish a recurring recovery test |
| P2 | Local SAML DNS and Cloud Shell prerequisites unresolved | Resolve intentionally in follow-up; the alternative SAML Toolkit and Graph Explorer paths enabled current validation |
| P2 | Directory sync, API automation, AWS integration outside this milestone | Revisit hybrid delta import and implement scoped read-only readiness reporting and separate SAML/SCIM exercises |

### Architecture decisions and implementation boundaries

- **Daily administrator:** existing Windows Hello device-bound Entra passkey rather than duplicating enrollment with Authenticator. This validates the credential, not a new Windows Hello for Business deployment.
- **Application scope:** SAML Toolkit and a local SAML test registration instead of an AWS/Office 365 rollout. The local app did not resolve; validation was performed with the working Toolkit.
- **API method:** Graph Explorer rather than a PowerShell automation deployment; readback and consent troubleshooting were performed interactively.
- **TAP:** one-time per issued credential, not a claim that every organizational TAP is single-use or restricted to only the pilot group.
- **Admin scope:** two role selections on a limited pilot, not coverage of all recommended privileged roles.
- **Release gate:** stopping in Report-only was intentional. Verified authentication and scope evaluation are not equivalent to enforcement or independent privileged recovery.

## Completion Summary

**Report-only pilot validation: completed for documented scenarios. Production rollout: not ready.**

- App and admin policy scopes evaluated using simulation and actual telemetry.
- Passkey authentication verified on iOS and Windows.
- Positive and insufficient-strength report-only outcomes observed.
- No live enforcement, blocking, tenant-wide security migration, or privileged recovery claimed.
- Both prepared emergency accounts lack Global Administrator assignments. Emergency 02 has no completed credential onboarding; both require independent, secure recovery design.
- The first emergency account has two credentials on one phone; independent resilience and use of both credentials were not established.
- Final admin negative event did not independently establish the precise password/TOTP method.
- Graph personal consent cleanup, high-risk event investigation, prior hybrid delta-import incident, and local SAML hostname issue remain open.

### Before production rollout

Verify licenses and role coverage; establish and test at least two independent cloud-only emergency administrators with permanent active Global Administrator assignments and separate phishing-resistant credentials; confirm exclusions and monitoring; reconcile method profiles and permissions; plan equivalent baseline controls before migrating away from Security Defaults; review report-only logs over representative users, applications and devices; obtain change approval; stage enforcement and maintain a tested rollback path. Review emergency sign-ins and exercise recovery at least every 90 days.

### Next goals and lessons learned

1. **Recovery readiness:** design Emergency 02's deferred certificate-based authentication (CBA/PKI) workstream, evaluate independent credentials and recovery dependencies, and test both permanent emergency administrator accounts. The exercise was deferred by design, not reported as a completed deployment.
2. **Baseline migration:** verify licensing, admin scope, emergency exclusions, alerting and replacement controls for Security Defaults; stage enforcement only after approvals and rollback validation.
3. **Operational follow-up:** investigate high-user-risk telemetry, personal Graph consent cleanup, local SAML DNS and previous hybrid delta-import failures.
4. **Skills progression:** expand into WHfB provisioning, synced-passkey design, privileged identity management and AWS SAML/SCIM integration.

The core learning was to distinguish method registration from enforcement, simulation from real telemetry, and successful sign-in from tested privileged recovery. Permission troubleshooting showed why delegated scopes, roles and consent scope must be verified separately.

## Business Impact

The project demonstrates a repeatable approach to reducing reliance on phishable authentication, restricting privileged access with authentication strength, and observing expected impact before enforcement. It also identifies recovery and consent risks early. No quantified risk reduction, real customer impact, or production availability benefit is claimed.

## Recruiter Snapshot

**Skills demonstrated:** Microsoft Entra ID, FIDO2, Microsoft Authenticator, Temporary Access Pass, authentication strengths, Conditional Access, role-based targeting, SAML enterprise application integration, audit/sign-in log analysis, delegated Microsoft Graph, consent governance, troubleshooting and safe change planning.

**Portfolio achievement:** Configured and validated a phishing-resistant authentication pilot in a simulated enterprise tenant using app- and role-scoped report-only policies, device-bound passkeys, What If, sign-in telemetry, and Graph-based credential verification. Documented authorization failures, consent remediation, and recovery readiness gaps.

## Evidence hygiene

Document account aliases are generic. The evidence directory contains selected authentic screenshots, cropped or permanently masked to exclude identifying account details, tenant names, UPNs, IP addresses, request/credential IDs, secrets, tokens and QR codes. Original raw files and duplicates are not distributed. The 49 selected screenshot files include three configuration-stage captures added after an evidence review; public authenticator model AAGUIDs are not unique user or credential identifiers. Some evidence consists of selected original screenshot excerpts rather than a full portal screen; no results were generated or reconstructed. The artifacts document observed test results, not live production enforcement. Review the sanitized evidence before publishing it externally.

## References

- [Identity Frontline — Passkeys in Microsoft Entra ID: Phishing-Resistant MFA, End to End](https://identityfrontline.com/blog-post-6.html) — educational reference for the initial project approach; independently adapted to this simulated environment.
- [Microsoft: Enable passkeys (FIDO2)](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2)
- [Microsoft: Create and manage custom authentication strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strength-advanced-options)
- [Microsoft: Security Defaults and Conditional Access migration](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)

- [Microsoft: Report-only policy impact](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)
- [Microsoft: Require phishing-resistant MFA for administrators](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-admin-phish-resistant-mfa)
- [Microsoft: What If tool](https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool)
- [Microsoft: Emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [Microsoft: Temporary Access Pass](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-temporary-access-pass)
- [Microsoft: Authenticator passkey profiles](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-enable-authenticator-passkey)
- [Microsoft: Windows passkeys](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-entra-passkeys-on-windows)
- [Microsoft Graph: List FIDO2 methods](https://learn.microsoft.com/en-us/graph/api/fido2authenticationmethod-list?view=graph-rest-1.0)
- [Microsoft Graph permissions](https://learn.microsoft.com/en-us/graph/permissions-reference)
