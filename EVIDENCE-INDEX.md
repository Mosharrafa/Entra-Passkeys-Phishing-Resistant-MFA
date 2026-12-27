# Atlantic Enterprise — Evidence Register

Selected original project screenshots. The PNGs are cropped/masked, or excerpted from actual source screenshots with no generated or reconstructed portal content. Some images omit identity and request fields, so correlation relies on the documented test sequence. Captions do not assert evidence beyond what is shown. The original files are private and excluded.

**Status:** Report-only evaluation; no live policy enforcement.

## Enrollment and application configuration

| ID / evidence | What it demonstrates | Form |
|---|---|---|
| [01-passkey-profiles](screenshots/01-passkey-profiles.png) | Default and custom device-bound registration profiles | panel crop |
| [02-passkey-targeting](screenshots/02-passkey-targeting.png) | All-users default profile and targeted pilot assignment | panel crop |
| [03-tap-warning](screenshots/03-tap-warning.png) | TAP scope change generated a lockout warning | panel crop |
| [04-tap-policy](screenshots/04-tap-policy.png) | TAP minimum, maximum, default duration and length | panel crop |
| [05-tap-issuance](screenshots/05-tap-issuance.png) | Individual TAP issuance: activation duration and one-time-use controls | panel crop |
| [06-pilot-security-info](screenshots/06-pilot-security-info.png) | Pilot credential registration: device-bound Authenticator iOS passkey | selected screenshot excerpts |
| [07-authentication-strength](screenshots/07-authentication-strength.png) | Custom authentication strength created alongside built-in strengths | panel crop |
| [08-app-exclusion](screenshots/08-app-exclusion.png) | Emergency group excluded from the app pilot | panel crop |
| [09-app-grant](screenshots/09-app-grant.png) | App pilot custom authentication strength and report-only mode | panel crop |
| [10-local-saml-dns-failure](screenshots/10-local-saml-dns-failure.png) | Browser could not reach the local SAML endpoint | selected screenshot excerpts |
| [11-saml-toolkit](screenshots/11-saml-toolkit.png) | Working SAML Toolkit page (account header omitted) | panel crop |
| [12-pilot-passkey-signin](screenshots/12-pilot-passkey-signin.png) | Interactive authentication method and successful passkey step | panel crop |
| [13-app-targets](screenshots/13-app-targets.png) | Two selected SAML resources | selected screenshot excerpts |
| [14-app-positive](screenshots/14-app-positive.png) | Actual app pilot evaluation: Report-only Success | panel crop |
| [15-app-insufficient](screenshots/15-app-insufficient.png) | Actual app pilot evaluation: User action required | panel crop |

## Graph investigation and consent

| ID / evidence | What it demonstrates | Form |
|---|---|---|
| [16-cloud-shell-blocker](screenshots/16-cloud-shell-blocker.png) | Cloud Shell subscription selection blocker | panel crop |
| [17-graph-user-403](screenshots/17-graph-user-403.png) | Graph user-read HTTP 403 and insufficient privileges | selected screenshot excerpts |
| [18-graph-admin-consent-revoke](screenshots/18-graph-admin-consent-revoke.png) | Revocation of organization-wide User.ReadBasic.All consent | selected screenshot excerpts |
| [19-graph-admin-consent-after](screenshots/19-graph-admin-consent-after.png) | Remaining three organization-wide delegated scopes | panel crop |
| [20-graph-user-200](screenshots/20-graph-user-200.png) | Successful Graph user read (HTTP 200; personal response omitted) | panel crop |
| [21-graph-fido2-403](screenshots/21-graph-fido2-403.png) | Graph FIDO2 read denied before permission remediation | selected screenshot excerpts |
| [22-graph-fido2-200](screenshots/22-graph-fido2-200.png) | Successful Graph FIDO2 read: model, attestation, device-bound and null last-used metadata | selected screenshot excerpts |
| [23-graph-personal-consent-error](screenshots/23-graph-personal-consent-error.png) | Personal consent revoke failed; follow-up remains open | panel crop |

## Emergency access and recovery readiness

| ID / evidence | What it demonstrates | Form |
|---|---|---|
| [24-emergency02-inventory](screenshots/24-emergency02-inventory.png) | Emergency 02: no usable authentication method at inventory | selected screenshot excerpts |
| [25-emergency01-attestation](screenshots/25-emergency01-attestation.png) | Emergency 01 authenticator attested and phishing resistant | panel crop |
| [26-emergency01-audit](screenshots/26-emergency01-audit.png) | Audit excerpt: registration successes and registration error | panel crop |
| [27-emergency01-tap](screenshots/27-emergency01-tap.png) | Emergency 01 TAP authentication succeeded | panel crop |
| [28-emergency01-credentials](screenshots/28-emergency01-credentials.png) | Emergency 01 security information: two device-bound passkeys | panel crop |
| [29-empty-authentication-details](screenshots/29-empty-authentication-details.png) | Interactive event lacking authentication step detail | selected screenshot excerpts |
| [30-emergency01-passkey](screenshots/30-emergency01-passkey.png) | Emergency 01: explicit device-bound passkey, succeeded true | panel crop |
| [31-emergency01-existing-policies](screenshots/31-emergency01-existing-policies.png) | Earlier emergency sign-in: existing report-only policies did not apply | panel crop |

## Scope and administrator validation

| ID / evidence | What it demonstrates | Form |
|---|---|---|
| [32-admin-windows-hello](screenshots/32-admin-windows-hello.png) | Daily admin existing Windows Hello device-bound passkey | panel crop |
| [33-admin-role-inventory](screenshots/33-admin-role-inventory.png) | Daily admin active direct Global Administrator and Hybrid Identity Administrator roles | panel crop |
| [34-admin-grant](screenshots/34-admin-grant.png) | Admin policy, phishing-resistant MFA strength and report-only setting | panel crop |
| [35-admin-exclusion](screenshots/35-admin-exclusion.png) | Emergency group excluded from privileged policy | panel crop |
| [36-admin-role-scope](screenshots/36-admin-role-scope.png) | Two directory roles selected; names not visible in this capture | panel crop |
| [37-policy-inventory](screenshots/37-policy-inventory.png) | Six Conditional Access policies, all Report-only | panel crop |
| [38-whatif-admin](screenshots/38-whatif-admin.png) | Admin What If: one applicable admin policy | panel crop |
| [39-whatif-pilot](screenshots/39-whatif-pilot.png) | Pilot What If: two existing pilot policies, not the admin policy | panel crop |
| [40-whatif-emergency01](screenshots/40-whatif-emergency01.png) | Emergency 01 What If: zero applicable policies for selected scenario | panel crop |
| [41-whatif-emergency02](screenshots/41-whatif-emergency02.png) | Emergency 02 What If: zero applicable policies for selected scenario | panel crop |
| [42-whatif-not-applied](screenshots/42-whatif-not-applied.png) | What If: non-application reason includes Users and groups | panel crop |
| [43-admin-positive-policy](screenshots/43-admin-positive-policy.png) | Actual admin sign-in: Report-only Success | panel crop |
| [44-admin-positive-auth](screenshots/44-admin-positive-auth.png) | Related interactive event: device-bound passkey succeeded and MFA previously satisfied | panel crop |
| [45-admin-insufficient-policy](screenshots/45-admin-insufficient-policy.png) | Actual admin sign-in: Report-only User action required | panel crop |
| [46-admin-insufficient-auth](screenshots/46-admin-insufficient-auth.png) | Related event: previously satisfied MFA, exact method not shown | panel crop |

## Additional configuration-stage evidence

| ID / evidence | What it demonstrates | Form |
|---|---|---|
| [47-profile-aaguid-allow](screenshots/47-profile-aaguid-allow.png) | Later edit shows attestation, device-bound type, specific AAGUID targeting, Allow behavior and Microsoft Authenticator for iOS | Panel crop; saved-state readback pending |
| [48-strength-aaguid-advanced](screenshots/48-strength-aaguid-advanced.png) | Advanced options show the public iOS Authenticator model AAGUID entered for the custom FIDO2 strength | Panel crop; model GUID is public, not user-specific |
| [49-strength-review-ios](screenshots/49-strength-review-ios.png) | Creation-stage review lists FIDO2 and Microsoft Authenticator (iOS) | Panel crop; combine with evidence 07 for creation; persisted advanced settings still to be verified |

## Evidence limitations

- Evidence 01 is the earlier inventory before the later AAGUID configuration shown in 47. Neither 47 nor 48 is by itself a fresh post-save readback. Evidence 49 and 07 establish review and creation of the custom strength, not a later readback of advanced options.

- The What If result alone does not independently prove group-based exclusion; the emergency accounts did not yet have the scoped admin roles.
- The actual admin insufficient-strength result does not independently identify the initial authentication method.
- Registration success does not demonstrate production enforcement or privileged recovery.
- The selected images omit redundant events, raw account data, and QR enrollment/sign-in challenges.
- The historical local DNS issue, Cloud Shell subscription issue, personal consent revocation and high-risk event remain unresolved unless specifically noted in the project report.
