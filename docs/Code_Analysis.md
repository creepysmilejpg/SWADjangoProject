# Part 1: Code Review

## 1. Code Review Strategy

Our team decided to use a combination of scenario-based code review, checklist-based code review, and automated code scanning to evaluate DefectDojo. Given the size of the codebase, reviewing the entire application would be impractical. Instead, we will focus on security-critical functions associated with the misuse cases, assurance claims, and threat models identified in our previous assignments.


### Scope of Code Review

The following modules and files were selected based on our previous security analysis:

| Module/File | Review Focus | Related Claim |
|---|---|---|
| `dojo/user/authentication.py` | API token authentication and expiration | Claim 1 |
| `dojo/importers/` | Scan import validation and integrity | Claim 1 |
| `dojo/tools/` | Processing and validation of external scan results | Claim 1 |
| `dojo/finding/` | Finding modifications and remediation activities | Claims 2 and 3 |
| `dojo/authorization/authorization.py` | Object-level authorization and access restrictions | Claims 3 and 4 |
| `dojo/auditlog/services.py` | Logging of finding, administrative, and configuration changes | Claims 2, 4, and 5 |
| `dojo/user/ui/views.py` | User administration and permission enforcement | Claim 4 |
| `dojo/product/ui/views.py` | Product membership and access management | Claims 3 and 4 |
| `dojo/jira/` | Credential protection, configuration, and webhook authentication | Claim 5 |
| `dojo/settings/settings.dist.py` | Security settings and default configurations | Claims 1–5 |

These areas allow us to focus on the five scenarios identified in our previous assignments while limiting the scope to relevant portions of the application.

### Targeted CWEs

The following CWEs will serve as a checklist during manual and automated code review:

| CWE | Weakness | Relevance to DefectDojo |
|---|---|---|
| CWE-862 | Missing Authorization | Unauthorized access to findings or administrative functions |
| CWE-639 | Authorization Bypass Through User-Controlled Key | Unauthorized access to another product's vulnerability information |
| CWE-287 | Improper Authentication | API token and webhook authentication |
| CWE-434 | Unrestricted Upload of File with Dangerous Type | Processing potentially malicious scan files |
| CWE-89 | SQL Injection | Database queries involving untrusted input |
| CWE-79 | Cross-Site Scripting | Displaying externally supplied vulnerability information |
| CWE-532 | Insertion of Sensitive Information into Log File | Exposure of credentials or webhook secrets through logging |
| CWE-256 | Plaintext Storage of a Password | Storage of Jira integration credentials |
| CWE-778 | Insufficient Logging | Incomplete auditing of security-sensitive changes |
| CWE-400 | Uncontrolled Resource Consumption | Resource exhaustion during scan imports and processing |

These CWEs represent potential weaknesses to investigate rather than confirmed vulnerabilities.

### Automated Code Scanning Tools

Our team selected Bandit and Semgrep for automated code scanning.

- **Bandit:** A static analysis tool designed to identify common security issues in Python source code.
- **Semgrep:** A static analysis tool that supports security-focused rules for Python and Django applications.

The tools were selected because DefectDojo primarily uses Python and Django. Automated scanning will help identify potentially insecure coding practices, while manual review will focus on authorization, application logic, credential handling, and audit coverage.

Automated findings will be reviewed manually to determine their validity and relevance to our hypothetical operational environment.

### Bandit Code review

Bandit 1.9.4 (Python 3.15.2) was run on 2026-12-07 against DefectDojo's `dojo/` for the files and directory's defined the "Scope of Code review section". All verdicts found in the table below are the human decided verdicts after evaluation by the code reviewer (Grant Nichter for bandit code review). AI was only used to provide insight's into the possible vulnerabilities and format the output from Bandit into a more readable format. 

#### Scan coverage

| Target | Scope | Lines of code | Issues | Low | Medium | High |
|---|---|---:|---:|---:|---:|---:|
| `user/authentication.py` | File | 140 | 0 | 0 | 0 | 0 |
| `importers/` | Directory (-r) | 5,552 | 0 | 0 | 0 | 0 |
| `tools/` | Directory (-r) | 62,228 | 7 | 5 | 2 | 0 |
| `finding/` | Directory (-r) | 12,114 | 7 | 0 | 7 | 0 |
| `authorization/authorization.py` | File | 182 | 0 | 0 | 0 | 0 |
| `auditlog/services.py` | File | 399 | 0 | 0 | 0 | 0 |
| `user/ui/views.py` | File | 624 | 0 | 0 | 0 | 0 |
| `product/ui/views.py` | File | 1,404 | 0 | 0 | 0 | 0 |
| `jira/` | Directory (-r) | 3,270 | 1 | 1 | 0 | 0 |
| `settings/settings.dist.py` | File | 1,656 | 0 | 0 | 0 | 0 |
| **Total** | | **87,569** | **15** | **6** | **9** | **0** |

#### Findings and evaluation

| # | Location | Bandit test | Severity | Confidence | CWE | Verdict | Rationale |
|---|---|---|---|---|---|---|---|
| 1 | `tools/contrast/parser.py:62` | B104 hardcoded_bind_all_interfaces | Medium | Medium | CWE-605 | False positive | `"0.0.0.0"` is a placeholder host stored on the finding's location record (`LocationData.url`) when parsing a Contrast report. No socket is bound. The line is already suppressed for Ruff (`# noqa: S104`), which Bandit does not honor. |
| 2 | `tools/contrast/parser.py:70` | B104 hardcoded_bind_all_interfaces | Medium | Medium | CWE-605 | False positive | Same pattern as #1 on the legacy `Endpoint` code path. No network binding. |
| 3 | `tools/fortify/fpr_parser.py:3` | B405 blacklist (xml.etree import) | Low | High | CWE-20 | False positive | `Element` is imported only for type hints. The uploaded FPR XML is parsed with `defusedxml.ElementTree.fromstring` (line 54), which mitigates XXE and entity-expansion attacks. |
| 4 | `tools/immuniweb/parser.py:135` | B105 hardcoded_password_string | Low | Medium | CWE-259 | False positive | Overwrites passwords in report examples with `"REDACTED"`. It removes a secret rather than storing one. |
| 5 | `tools/rusty_hog/parser.py:76` | B105 hardcoded_password_string | Low | Medium | CWE-259 | False positive | Empty-string initialization of a variable named `found_secret_string`. No credential. |
| 6 | `tools/trivy/parser.py:58` | B105 hardcoded_password_string | Low | Medium | CWE-259 | False positive | Markdown template for describing secrets Trivy detects. Flagged only because of `SECRET` in the constant name. |
| 7 | `tools/trivy_operator/secrets_handler.py:14` | B105 hardcoded_password_string | Low | Medium | CWE-259 | False positive | Same template as #6, in the Trivy Operator parser. |
| 8 | `finding/deduplication.py:1002` | B608 hardcoded_sql_expressions | Medium | Medium | CWE-89 | False positive | Only the table name is interpolated. It comes from model metadata and is quoted by `connection.ops.quote_name()`. The IDs are passed as a bound parameter. |
| 9 | `finding/deduplication.py:1729` | B608 hardcoded_sql_expressions | Medium | Low | CWE-89 | False positive | All interpolated identifiers come from model metadata. The only caller (`management/commands/dedupe.py:168`) passes `fields=["hash_code"]`, and every row value is bound as a parameter. |
| 10 | `finding/helper.py:1268` | B608 hardcoded_sql_expressions | Medium | Medium | CWE-89 | False positive | Same pattern as #8. `finding.id` is passed as a bound parameter. |
| 11 | `finding/ui/forms.py:91` | B703 django_mark_safe | Medium | High | CWE-80 | Accepted risk | `BulletListDisplayWidget` builds unescaped HTML and passes it to `mark_safe()`. Its only input is the hard-coded `CVSS_CALCULATOR_URLS` dict, so no user data reaches it today. It would become XSS if user or database values were passed in. Hardening: `format_html_join()`. |
| 12 | `finding/ui/forms.py:91` | B308 blacklist (mark_safe) | Medium | High | CWE-79 | Accepted risk | Duplicate of #11 (same line, reported under B308). |
| 13 | `finding/ui/views.py:1789` | B703 django_mark_safe | Medium | High | CWE-80 | Needs more review | `mark_safe()` wraps a string built with `.format()`. The inserted value is `reverse("edit_template", args=(template.id,))`, a Django-generated URL with an integer ID, so no user input appears to reach it. Pending further review. Using `format_html()` would remove the need for `mark_safe()`. |
| 14 | `finding/ui/views.py:1789` | B308 blacklist (mark_safe) | Medium | High | CWE-79 | Needs more review | Duplicate of #13 (same line, reported under B308). |
| 15 | `jira/api/serializers.py:92` | B105 hardcoded_password_string | Low | Medium | CWE-259 | False positive | `"password"` is the field name in a validation-error dict. The string is the error message, not a credential. |

**Summary:** Bandit reported 15 findings on 13 unique lines. B703 and B308 both flag each `mark_safe()` call, so those lines count twice. None were High severity. Verdicts: 11 false positive, 2 accepted risk, 2 needs more review. The two that need more review are both very low priority vulnerabilities that that are more of a formatting/best practices issue than a true concerning vulnerability. They are added into the "needs more review" designation because it is something that should be fixed. However depending on the priorities of the developers, this is likely something that would fall under the "accepted risk" catagory in most orgonizations.   

## 2. Documentation of Code Review Strategy

### What challenges did you expect before starting the code review?

One of the main challenges we anticipated was the size and complexity of DefectDojo's codebase. Reviewing every file would be difficult within the timeframe of this assignment. We also anticipated challenges in understanding how authentication, authorization, scan imports, and external integrations interact throughout the application.

Another concern was distinguishing legitimate security findings from false positives generated by automated scanning tools. Django provides several built-in security mechanisms, so identifying potentially insecure code does not necessarily mean that an exploitable vulnerability exists.

### How did your code review strategy attempt to address the anticipated challenges?

To address these challenges, we limited the scope of our review to modules and files associated with our previous misuse cases, assurance claims, and threat models. This allows us to prioritize functionality that presents the greatest risk within our hypothetical enterprise environment.

The CWE checklist provides a consistent set of weaknesses for team members to investigate. Using Bandit and Semgrep alongside manual review allows us to identify common security issues while considering the context in which the code operates.

Findings will be documented with their relevant source file, code location, CWE classification, potential impact, and recommended remediation where applicable. Using the same DefectDojo commit also helps maintain consistency across the team's review.

## 3. Findings from Manual Code Review

### Version and method

All findings below refer to DefectDojo release **3.6.0** (commit [`8b772b7`](https://github.com/DefectDojo/django-DefectDojo/tree/8b772b7e26b58e00b81bcdde641138492dc2e885), 7 December 2026). Every source link is pinned to that commit so line numbers stay valid.

The manual review walked each file in the scope table in Section 1 against the CWE checklist, starting from the rebuttals in our assurance cases (R1.1 through R5.5). Two adjustments to the planned scope were needed once we opened the code:

- **UI authorization is no longer inside the views.** In this release most UI views carry no authorization decorator. The check is made by `AuthorizationMiddleware` ([`dojo/authorization/middleware.py`](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/authorization/middleware.py)) using a URL-name-to-permission table ([`dojo/authorization/url_permissions.py`](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/authorization/url_permissions.py)). Reviewing `authorization.py` alone would have missed how it is called, so both files were added to the review.
- **Supporting files were followed where a scoped view depends on them**: the Jira forms and API serializer, the user forms, `dojo/tools/utils.py` (archive handling), and `dojo/authorization/api_permissions.py` (import permission).

### Summary of manual findings

| ID | Finding | CWE | Claim / rebuttal | Rating |
|---|---|---|---|---|
| M-1 | Access-list (`authorized_users`) changes leave no audit record | CWE-778 | Claim 4 / R4.2 | High |
| M-2 | Jira password/API token stored in plaintext | CWE-256 | Claim 5 / R5.1 | High |
| M-3 | Jira instance and System Settings changes are not in the audit log | CWE-778 | Claim 5 / R5.5 | Medium |
| M-4 | Jira webhook authentication is a secret in the URL path and can be switched off | CWE-598, CWE-306 | Claim 5 / R5.3 | Medium |
| M-5 | Authorization middleware allows requests whose URL has no permission entry | CWE-862, CWE-636 | Claim 3 / R3.1 | Medium (latent) |
| M-6 | Authorization is all-or-nothing per Asset; any authorized user can risk-accept, and staff bypass every access list | CWE-285, CWE-269 | Claim 2 / R2.1, R2.3; Claim 3 / R3.3 | Medium |
| M-7 | API token expiry exists but defaults to "never"; login rate limiting defaults to off | CWE-613, CWE-307 | Claim 1 / R1.1; Claim 4 / R4.1, R4.5 | Medium |
| M-8 | Transport and cookie protections are off in the shipped defaults | CWE-1188, CWE-614 | Claims 1-5 | Medium |
| M-9 | Webhook responses echo request content with a `text/html` content type | CWE-79 | Claim 5 | Low |

Ratings are our judgment for the hypothetical environment in our proposal (a 5,000-employee enterprise running the OSS edition with CI/CD imports and a Jira integration). They are not CVSS scores.

### M-1: Access-list changes leave no audit record (CWE-778)

**Where.** Membership is changed through the `authorized_users` ManyToMany manager in eight places, six of them in scope:

- [`dojo/user/ui/views.py` L572, L598, L620, L638](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/user/ui/views.py#L561-L646) (`authorize_user_for_products`, `authorize_user_for_product_types`, `revoke_user_from_product`, `revoke_user_from_product_type`)
- [`dojo/product/ui/views.py` L1693, L1715](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/product/ui/views.py#L1684-L1721) (`add_product_authorized_users`, `delete_product_authorized_user`)
- `dojo/product_type/ui/views.py` L203, L224 (outside our scope table, same pattern)

**What we found.** `register_django_pghistory_models()` in [`dojo/auditlog/services.py` L179-L440](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/auditlog/services.py#L179-L440) tracks `Product` and `Product_Type`, but a ManyToMany change writes only to the auto-generated through table, which is not registered. None of the six functions writes a log line, sends a notification, or sets a pghistory context. The only trace is a transient success banner shown to the acting user. A search of the codebase found no `m2m_changed` receiver for these relations.

**Impact.** Granting a user access to an Asset is the single most security-relevant administrative action in the OSS edition, because membership is the whole authorization model (see M-6). An insider with staff status can add an account to an Asset, read or change its findings, and remove the account again with nothing in the audit tables. This confirms the gap we predicted under R4.2.

**Recommendation.** Register the two through tables with pghistory. The same file already does this for `Finding.reviewers` ([L344-L362](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/auditlog/services.py#L344-L362)) by declaring a proxy of the through model and tracking insert and delete events, so the fix follows an existing pattern and is a good candidate for our upstream contribution. Until then, the organization should alert on writes to `dojo_product_authorized_users` and `dojo_product_type_authorized_users` at the database level.

### M-2: Jira password/API token stored in plaintext (CWE-256)

**Where.** [`dojo/jira/models.py` L14](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/jira/models.py#L14): `password = models.CharField(max_length=2000, ...)`.

**What we found.** The value is read back as-is and passed to the Jira client ([`dojo/jira/helper.py` L442-L456](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/jira/helper.py#L442-L456), L1621). DefectDojo ships a field-encryption helper (`dojo_crypto_encrypt` / `prepare_for_view` in `dojo/utils.py`, keyed by `DD_CREDENTIAL_AES_256_KEY`), but the Jira model does not use it.

The surrounding handling is sound, which narrows the exposure to the database itself:

- The API serializer marks the field write-only ([`dojo/jira/api/serializers.py` L71-L77](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/jira/api/serializers.py#L71-L93)). This closes R5.2 by inspection.
- The UI form uses `PasswordInput` and never renders the stored value.
- Both the form ([`dojo/jira/forms.py` L98-L104](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/jira/forms.py#L98-L104)) and the serializer refuse to reuse the stored password when the instance URL changes. Without that check, someone able to edit the configuration could point the URL at a server they control and have DefectDojo send the stored credential to it.
- No log statement in the scoped files includes a password, token, or secret (CWE-532 checked, nothing found).

**Impact.** Anyone with read access to the database, a database backup, or a SQL dump obtains a working Jira credential. In our environment that account can create and transition issues across engineering projects.

**Recommendation.** Encrypt the column with the existing helper, and until that exists use a dedicated low-privilege Jira service account, an API token instead of a password, and encrypted database storage and backups.

### M-3: Jira instance and System Settings changes are not in the audit log (CWE-778)

**Where.** [`dojo/auditlog/services.py` L196-L212](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/auditlog/services.py#L196-L212) (the list of tracked models) and [`dojo/jira/views.py` L485-L520](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/jira/views.py#L471-L521).

**What we found.** The tracked models are `Dojo_User`, `Endpoint`, `Engagement`, `Finding`, `Finding_Group`, `Product_Type`, `Product`, `Test`, `Risk_Acceptance`, `Finding_Template`, `Notification_Webhooks`, the finding-reviewers through table, `Location`, `URL`, and the tag through tables. `JIRA_Instance`, `JIRA_Project`, and `System_Settings` are not among them. Jira add, edit, and delete do raise an in-app notification (`jira_config_added`, `jira_config_edited`, `jira_config_deleted`) that names the acting user, but a notification is not an audit record: it carries no before and after values and users can dismiss it. System Settings changes, which include the webhook secret and the "disable webhook secret" toggle from M-4, produce nothing.

This resolves the item we left as "pending verification" under R5.5: it is a gap of the same kind as R4.2.

**Recommendation.** Add `JIRA_Instance` (excluding the `password` column, as is already done for `Dojo_User.password` and the webhook header fields), `JIRA_Project`, and `System_Settings` (excluding `jira_webhook_secret`) to the tracked models.

### M-4: Jira webhook authentication (CWE-598, CWE-306)

**Where.** [`dojo/jira/urls.py` L6-L9](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/jira/urls.py#L6-L9) and [`dojo/jira/views.py` L53-L90](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/jira/views.py#L53-L90).

**What we found.**

1. The shared secret is a path segment (`/jira/webhook/<secret>`). Paths are written to reverse-proxy access logs and stored in the Jira webhook configuration, so the secret is exposed to anyone who can read either (CWE-598, related CWE-532).
2. When `System_Settings.disable_jira_webhook_secret` is set, the view skips the comparison and processes the body unauthenticated (L77-L86). The endpoint is CSRF-exempt and login-exempt by design, so in that state any network client that knows a linked Jira issue id can change the status of the corresponding findings through `process_resolution_from_jira` and add notes to them.
3. A wrong secret is logged at `info` level with no source address and is not rate limited.

Things done correctly: the comparison uses `hmac.compare_digest` (L84), an empty configured secret is rejected rather than matched, only `POST` with `application/json` is accepted, and processing runs inside a pghistory context labelled `jira_webhook`, so the resulting finding changes are attributable to the webhook.

**Impact.** Finding status is the data our Claim 2 protects. An unauthenticated or leaked-secret webhook is a path to changing it without a DefectDojo account.

**Recommendation.** Treat `disable_jira_webhook_secret` as prohibited in the deployment baseline and monitor it (see M-3), restrict the webhook path to Jira's address range at the reverse proxy, exclude the path from access logs or mask it, and rotate the secret on a schedule. Upstream, moving the secret to a header or validating a signed payload would remove the logging exposure.

### M-5: Authorization middleware fails open (CWE-862, CWE-636)

**Where.** [`dojo/authorization/middleware.py` L28-L31](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/authorization/middleware.py#L19-L53):

```python
url_name = resolver_match.url_name
checks = URL_PERMISSIONS.get(url_name)
if not checks:
    return
```

**What we found.** If a URL name has no entry in `URL_PERMISSIONS`, the middleware returns and the view runs for any logged-in user. Protection of that route then depends entirely on the view doing its own check. The same file fails closed for a different mistake (a mismatched kwarg name raises `PermissionDenied`, L45-L49), so the two error cases are handled inconsistently.

We tested whether this is exploitable today in our scope. For every named route in `dojo/finding/ui/urls.py`, `dojo/user/ui/urls.py`, `dojo/jira/urls.py`, and `dojo/asset/urls.py` (the product routes), we compared the name against `URL_PERMISSIONS` and, where it was absent, read the view for an inline check. **Every unmapped route had one**: `user_has_permission_or_403` or an authorized-queryset filter for finding and product views, `user_has_configuration_permission` for the Jira views, `user_passes_test(is_staff)` for the four membership views, and the remaining unmapped user routes act only on `request.user`. We found no missing authorization in scope, so R3.1 holds for release 3.6.0.

**Impact.** The risk is latent. The design makes the next missing check silent: a new view added without a table entry or inline call ships with no authorization and no test failure. DefectDojo's advisory history (the IDOR advisories cited in our proposal) shows this class of mistake recurs.

**Recommendation.** Deny by default: keep an explicit allow-list of routes that are intentionally unmapped and raise `PermissionDenied` for anything else, or add a unit test that fails when a URL name is neither in `URL_PERMISSIONS` nor in that allow-list. For our organization, the route-coverage comparison above should be repeated on every upgrade.

### M-6: All-or-nothing authorization, and what it means for risk acceptance (CWE-285, CWE-269)

**Where.** [`dojo/authorization/authorization.py` L78-L134](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/authorization/authorization.py#L78-L134) and [`dojo/authorization/roles_permissions.py` L324-L360](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/authorization/roles_permissions.py#L324-L360).

**What we found.** The code confirms what the module docstring states: the Reader/Writer/Maintainer/Owner roles are inert stubs in OSS. Every permission collapses to one of a few actions by its name suffix, and the decision is:

- superuser: always allowed;
- `Delete` and `*_Manage_*` actions: `is_staff` required;
- `View`, `Edit`, `Add`, `Import`: allowed if the user is staff **or** is on the Asset's (or its Organization's) `authorized_users` list.

Three consequences matter for our claims:

1. `Risk_Acceptance` is mapped to `Edit` (L345-L346). Any user on an Asset's access list can accept risk on its findings, including the developer who owns the fix. This is the R2.1 gap, now confirmed in code.
2. Simple risk acceptance ([`dojo/risk_acceptance/helper.py` L823-L846](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/risk_acceptance/helper.py#L823-L846)) sets `risk_accepted = True` and `active = False` directly on the finding. No `Risk_Acceptance` object is created, so there is no expiration date, no approver, and nothing for the expiration job to act on (R2.3). It is gated only by the per-Asset `enable_simple_risk_acceptance` flag and leaves a note on the finding.
3. Staff status bypasses the access list for every non-destructive action on every Asset (L125-L131). Seven decision points in `authorization.py` and `query_registrations.py` and four view decorators rely on the flag alone (R3.3).

**A correction to our earlier assessment.** In the assurance-case document we wrote that an authorized non-staff user can delete findings on their own Asset. In 3.6.0 that is no longer true: `Delete` requires `is_staff` (L110-L111), so the sub-claim "only staff accounts can delete findings" under R2.5 now holds in code. Membership management is also staff-only, so an ordinary authorized user cannot add others to an Asset.

**Recommendation.** Leave `enable_simple_risk_acceptance` off for every Asset so that acceptances go through the full workflow with an expiration date; keep developers off `authorized_users` where they only need to read (there is no read-only role, so this means giving them reports rather than accounts); and keep the staff list short and reviewed, since staff is effectively a global read/write role.

### M-7: Token expiry and rate limiting exist but are off by default (CWE-613, CWE-307)

**Where.** [`dojo/user/authentication.py` L18-L77](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/user/authentication.py#L18-L77) and [`dojo/settings/settings.dist.py` L275-L313](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/settings/settings.dist.py#L275-L313).

**What we found.** This is a second correction to our earlier documents. We recorded under E1.1.4 that OSS API tokens have no expiration. Release 3.6.0 has `ExpiringTokenAuthentication`, which rejects a token once it is older than `DD_API_TOKEN_DEFAULT_EXPIRY_DAYS` or past a per-user `token_expiry`. The implementation is careful: expiry is computed from the token's `created` timestamp at authentication time instead of being stamped at creation, so no token-minting path can skip it; rotation deletes the old token before creating the new one; and accounts that owe a forced password reset cannot use the API.

The weakness is the default. `DD_API_TOKEN_DEFAULT_EXPIRY_DAYS` is `0`, which the code treats as "never expires" (L18-L24). A stolen pipeline token therefore stays valid indefinitely on an unconfigured install, which is the R1.1 scenario. Similarly, `DojoBasicAuthentication` only counts failed attempts when `DD_RATE_LIMITER_BLOCK` is on, and `DD_RATE_LIMITER_ENABLED`, `DD_RATE_LIMITER_BLOCK`, and `DD_RATE_LIMITER_ACCOUNT_LOCKOUT` all default to `False`, so password guessing against the login page and API is unthrottled out of the box. The `REST_FRAMEWORK` block also sets no DRF throttle classes.

There is still no last-used timestamp on tokens, so the token inventory with usage dates under R4.5 remains unavailable.

**Recommendation.** Set `DD_API_TOKEN_DEFAULT_EXPIRY_DAYS=90` to meet our SR for pipeline tokens (this replaces the rotation script we expected to need), and enable all three rate-limiter settings.

### M-8: Transport and cookie protections are off in the shipped defaults (CWE-1188, CWE-614)

**Where.** [`dojo/settings/settings.dist.py` L56-L78](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/settings/settings.dist.py#L56-L78) and L165.

| Setting | Default | Effect of the default |
|---|---|---|
| `DD_SESSION_COOKIE_SECURE` | `False` | Session cookie may be sent over plain HTTP |
| `DD_CSRF_COOKIE_SECURE` | `False` | Same for the CSRF cookie |
| `DD_SECURE_SSL_REDIRECT` | `False` | No redirect from HTTP to HTTPS |
| `DD_SECURE_HSTS_INCLUDE_SUBDOMAINS` | `False` | HSTS is only set when this is `True`, so no HSTS header by default |
| `DD_SECURE_PROXY_SSL_HEADER` | `False` | Django cannot tell that a proxied request was HTTPS |
| `DD_SESSION_COOKIE_AGE` | 14 days | Long-lived sessions for a tool holding vulnerability data |
| `DD_CREDENTIAL_AES_256_KEY` | `"."` | Placeholder key for the field-encryption helper |

Defaults that are already safe: `DD_DEBUG=False`, `DD_DJANGO_ADMIN_ENABLED=False`, `HttpOnly` on both cookies, `nosniff`, `DD_ENABLE_AUDITLOG=True`, audit retention unlimited (`-1`), and `DD_SECRET_KEY` has no usable default so the application will not run with a blank key. `dojo/checks.py` also raises a Django system-check message when the secret key or AES key matches the value shipped in the Docker Compose file.

**Impact.** These are deployment defaults, not code defects, but they decide whether the session and token protections reviewed above work in practice (R3.4, R4.1). They match the documentation gaps we listed in the requirements assignment.

**Recommendation.** Our hardening checklist should set the first five to `True`, shorten the session age, and set a random AES key.

### M-9: Webhook responses echo request content as `text/html` (CWE-79)

**Where.** [`dojo/jira/views.py` L36-L50](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/jira/views.py#L36-L50), with callers at L95, L99, L114, and L128.

`webhook_responser_handler` returns `HttpResponse(message)` with Django's default `text/html` content type, and several messages interpolate values from the request body (the `webhookEvent` name, the Jira issue id, the JSON parse error). We rate this low: reaching those lines requires a `POST` with an `application/json` body (and the secret, unless M-4 applies), which a browser will not send cross-site as a page navigation, and `nosniff` is on. Setting `content_type="text/plain"` would remove the question entirely.

### Controls we reviewed and found adequate

| Area | What we verified | Rebuttal |
|---|---|---|
| Import authorization | `UserHasImportPermission` and `check_auto_create_permission` ([`api_permissions.py` L526 and L1216](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/authorization/api_permissions.py#L526-L570)) resolve the target engagement and product before validation, reject inconsistent identifiers (an engagement id from one Asset with the name of another), and require `import` plus `add` on the existing Asset. Auto-creating a new Asset requires rights on the Organization. | R1.2 |
| Archive handling | `safe_open_zip` ([`dojo/tools/utils.py` L11-L59](https://github.com/DefectDojo/django-DefectDojo/blob/8b772b7e26b58e00b81bcdde641138492dc2e885/dojo/tools/utils.py#L11-L59)) enforces member count, per-member size, total size, and compression ratio from the central directory before any data is read. Every archive-reading parser in `dojo/tools/` goes through it. Upload size is capped by `DD_SCAN_FILE_MAX_SIZE` (100 MB). | R1.3 (CWE-400, CWE-434) |
| XML parsing | 36 parser modules import `defusedxml`. The four modules that import `lxml` use only its HTML parser, which does not resolve external entities. No parser calls the standard-library XML parsers. | R1.3 (CWE-611) |
| SQL | All ten raw `cursor.execute` calls in scope bind values as parameters; the only interpolated text is table and column names taken from model metadata. | CWE-89 |
| Output encoding | The two `mark_safe` calls in `dojo/finding/ui/` wrap a constant dictionary of CVSS calculator links and a URL built by `reverse()`; no finding content reaches them. | CWE-79 |
| Password handling | `AddDojoUserForm` and `ChangePasswordForm` run `validate_password` with seven configured validators before the views call `set_password`. | R4.1 |
| User administration | Non-superusers cannot grant staff or superuser status (the fields are disabled server-side in `EditDojoUserForm` and checked again in the view), cannot edit a superuser, and cannot change another user's username or email, which blocks takeover through password reset. | R4.3 |
| Finding image tokens | The login-exempt image URL uses a single-use token that is deleted on first use and bound to the requesting user, followed by a `view` permission check on the owning object. | R3.1 |

### Result against the CWE checklist

| CWE | Result of manual review |
|---|---|
| CWE-862 Missing Authorization | No missing check in scope; fail-open design recorded as M-5 |
| CWE-639 Authorization Bypass Through User-Controlled Key | None found; object ids from the URL are checked by the middleware or inline, and bulk update filters the posted ids to an authorized queryset |
| CWE-287 Improper Authentication | Token and Basic authentication are sound; webhook weaknesses recorded as M-4; weak defaults as M-7 |
| CWE-434 Unrestricted Upload | Not found; scan files are parsed as data, size-limited, and archive-limited |
| CWE-89 SQL Injection | Not found |
| CWE-79 Cross-Site Scripting | One low-severity item (M-9) |
| CWE-532 Sensitive Information in Log File | No secret is logged in scope; the webhook secret reaches access logs through the URL (M-4) |
| CWE-256 Plaintext Storage of a Password | Confirmed (M-2) |
| CWE-778 Insufficient Logging | Confirmed (M-1, M-3) |
| CWE-400 Uncontrolled Resource Consumption | Archive and size limits present; no throttling by default (M-7) |

## 4. Findings from Automated Code Scanning (Semgrep)

### Setup

| Item | Value |
|---|---|
| Tool | Semgrep Community Edition 1.188.0 |
| Target | DefectDojo 3.6.0, commit `8b772b7`, the paths in the Section 1 scope table (874 Python files) plus `dojo/authorization/` for the custom rules |
| Rule set 1 | Semgrep community rules from [semgrep/semgrep-rules](https://github.com/semgrep/semgrep-rules) at commit `8eb1ac1`: `python/django`, `python/lang`, `python/requests`, `python/cryptography`, `python/jwt`, `python/pycryptodome`, `generic/secrets` |
| Rule set 2 | Twelve rules we wrote for this project, one per checklist CWE or assurance-case rebuttal: [`team5-defectdojo-rules.yml`](./code-review/semgrep/team5-defectdojo-rules.yml) |

Commands, run from the root of the DefectDojo checkout:

```bash
SCOPE="dojo/user/authentication.py dojo/importers dojo/tools dojo/finding \
  dojo/authorization/authorization.py dojo/auditlog/services.py dojo/user/ui/views.py \
  dojo/product/ui/views.py dojo/jira dojo/settings/settings.dist.py"

# Rule set 1: community rules
semgrep scan --metrics=off --no-git-ignore \
  --config semgrep-rules/python/django --config semgrep-rules/python/lang \
  --config semgrep-rules/python/requests --config semgrep-rules/python/cryptography \
  --config semgrep-rules/python/jwt --config semgrep-rules/python/pycryptodome \
  --config semgrep-rules/generic/secrets \
  --sarif-output semgrep-community-results.sarif --json-output semgrep-community-results.json \
  --text-output semgrep-community-results.txt $SCOPE

# Rule set 2: team rules (authorization.py widened to the whole dojo/authorization package)
semgrep scan --metrics=off --no-git-ignore --config team5-defectdojo-rules.yml \
  --sarif-output semgrep-custom-results.sarif --json-output semgrep-custom-results.json \
  --text-output semgrep-custom-results.txt ${SCOPE/dojo\/authorization\/authorization.py/dojo\/authorization}
```

### Tool outputs

| Output | Community rules | Team rules |
|---|---|---|
| Human-readable report | [`semgrep-community-results.txt`](./code-review/semgrep/semgrep-community-results.txt) | [`semgrep-custom-results.txt`](./code-review/semgrep/semgrep-custom-results.txt) |
| SARIF | [`semgrep-community-results.sarif`](./code-review/semgrep/semgrep-community-results.sarif) | [`semgrep-custom-results.sarif`](./code-review/semgrep/semgrep-custom-results.sarif) |
| JSON | [`semgrep-community-results.json`](./code-review/semgrep/semgrep-community-results.json) | [`semgrep-custom-results.json`](./code-review/semgrep/semgrep-custom-results.json) |

### Rule set 1: community rules

The scan produced **209 results with no scan errors**. 190 of them come from correctness and maintainability rules with no CWE (for example, 99 `is-function-without-parentheses` hits on Django properties such as `user.is_superuser`, and 61 model-field style hits). We did not triage those further. The remaining **19 results carry a CWE**, and each was reviewed by hand:

| Rule | CWE | Hits | Location | Triage | Reason |
|---|---|---|---|---|---|
| `use-defused-xml` | CWE-611 | 7 | Seven parsers in `dojo/tools/` | False positive | The flagged lines import only an exception class (`xml.dom.NamespaceErr`) or a type (`Element`). Parsing in all seven files is done with `defusedxml`. |
| `non-literal-import` | CWE-706 | 4 | `dojo/jira/helper.py` L462, L480; `dojo/tools/factory.py` L102; `dojo/tools/parser_test.py` L15 | False positive | Module names come from Django settings or from directory names inside the installed package, never from a request. |
| `avoid-mark-safe` | CWE-79 | 2 | `dojo/finding/ui/forms.py` L91; `dojo/finding/ui/views.py` L1789 | False positive | Constant link dictionary and a `reverse()` URL (see the controls table in Section 3). |
| `unvalidated-password` | CWE-521 | 2 | `dojo/user/ui/views.py` L331, L390 | False positive | Validation happens in the form field (`validators=[validate_password]`) before the view runs, which the rule cannot see. |
| `tainted-sql-string` | CWE-915 | 1 | `dojo/product/ui/views.py` L965 | False positive | The line is a `logger.info` call; the rule matched the words "Create ... in" in the message. No SQL is involved. |
| `django-using-request-post-after-is-valid` | CWE-20 | 1 | `dojo/finding/ui/views.py` L1485 | True positive, low | `remediation_date` validates the form and then reads the raw `request.POST` value instead of `form.cleaned_data`. The form has just validated the same field, so the practical effect is small, but `cleaned_data` is the correct source. |
| `no-csrf-exempt` | CWE-352 | 1 | `dojo/jira/views.py` L53 | Accepted by design | A server-to-server webhook cannot carry a CSRF token. This makes the webhook secret the only control, which is finding M-4. |
| `direct-use-of-httpresponse` | CWE-79 | 1 | `dojo/jira/views.py` L50 | True positive, low | Finding M-9. |
| `missing-throttle-config` | CWE-770 | 1 | `dojo/settings/settings.dist.py` L853 | True positive | No DRF throttle classes are configured. Part of finding M-7. |

Out of 19 security results, 3 were true positives (all low or configuration-level), 1 was accepted by design, and 15 were false positives. The `generic/secrets` rules found no hard-coded credentials in scope.

### Rule set 2: team rules

Generic rules cannot know that `authorized_users` is DefectDojo's access list or that the audit log depends on pghistory registration, so the weaknesses our assurance cases predicted are invisible to them. We wrote twelve project-specific rules to search for those patterns directly. They are inventory rules: a match is a place to review. The scan produced **54 results**:

| Rule | CWE | Hits | Outcome |
|---|---|---|---|
| `dd-authorized-users-change-without-audit` | CWE-778 | 6 | All six confirmed. Finding M-1. |
| `dd-plaintext-credential-model-field` | CWE-256 | 1 | Confirmed, `dojo/jira/models.py` L14. Finding M-2. |
| `dd-secret-in-url-path` | CWE-598 | 3 | Two webhook routes confirmed (M-4). The third, `finding/image/<token>`, is a single-use token bound to the user and was judged acceptable. |
| `dd-authentication-toggle` | CWE-306 | 1 | Confirmed, `dojo/jira/views.py` L77. Finding M-4. |
| `dd-fail-open-authorization-lookup` | CWE-862 | 1 | Confirmed, `dojo/authorization/middleware.py` L29. Finding M-5. |
| `dd-staff-flag-authorization` | CWE-285 | 11 | Inventory of every decision made on `is_staff` alone. Supports finding M-6 and the staff-account review under R3.3. |
| `dd-insecure-default-setting` | CWE-1188 | 10 | All ten confirmed as shipped defaults. Findings M-7 and M-8. |
| `dd-httpresponse-dynamic-body` | CWE-79 | 8 | All in the Jira webhook view. Finding M-9. |
| `dd-xml-parser-inventory` | CWE-611 | 3 | All three use the `lxml` HTML parser; no external entity resolution. This is the static-analysis evidence planned as E1.3.4. |
| `dd-raw-sql` | CWE-89 | 10 | All ten parameterized. No finding. |
| `dd-archive-opened-without-safe-wrapper` | CWE-409 | 0 | No parser opens an archive outside `safe_open_zip`. |
| `dd-unsafe-deserialization` | CWE-502 | 0 | No `pickle`, `yaml.load`, `eval`, or `exec` on scan content. |

The two rules with zero hits are useful results in their own right: they are repeatable evidence for R1.3 that can be re-run on every DefectDojo upgrade.

### Observations on automated scanning

- The community rules were good at confirming the absence of common injection patterns but produced no finding that the manual review had not already reached, and four out of five security results were false positives. The cause is the same in most cases: the rule sees one line and cannot follow validation or authorization performed in a form, a middleware, or a settings lookup.
- Every Medium and High finding in Section 3 is a design or configuration weakness (missing audit coverage, plaintext storage, fail-open lookup, insecure default). None is a pattern a general-purpose rule set looks for. They were found by reading the code with the assurance cases in hand and then encoded as custom rules so they can be checked again mechanically.
- Semgrep's community edition analyzes one file at a time. It could not have established the positive result in M-5 (every unmapped route has an inline check), which required comparing URL files, the permission table, and view bodies together.

---

# Part 2: Key Findings and Contributions

## 1. Summary of findings

We reviewed DefectDojo 3.6.0 in the modules tied to our five assurance claims, by hand and with Semgrep (community rules plus twelve rules we wrote for this project). The full findings are in Part 1, Sections 3 and 4. This section summarizes the ones that matter most for our hypothetical environment: a 5,000-employee enterprise security department running the OSS edition, with CI/CD pipelines importing scans through the API and a Jira integration pushing findings to engineering teams.

### Significant findings mapped to CWEs

| # | Finding | CWE | Found by | Perceived risk in our environment |
|---|---|---|---|---|
| M-1 | Adding or removing a user on an Asset's or Organization's access list leaves no audit record | CWE-778 Insufficient Logging | Manual; custom Semgrep rule (6 hits) | **High.** With thousands of employees and many Assets, access-list membership is the only thing separating one team's vulnerability data from another's. A staff insider can grant access, use it, and remove it with no trace, and an auditor cannot answer "who had access to this application last quarter?" |
| M-2 | The Jira password or API token is stored in plaintext in the database | CWE-256 Plaintext Storage of a Password | Manual; custom Semgrep rule (1 hit) | **High.** One database dump or backup yields a credential that can create and transition issues across the company's engineering projects. The exposure reaches beyond DefectDojo into a system every development team depends on. |
| M-3 | Changes to Jira instances and System Settings are not in the audit log | CWE-778 Insufficient Logging | Manual | **Medium.** The settings that are not audited include the one that turns off webhook authentication (M-4), so a weakening of the integration cannot be traced to an account or a time. |
| M-4 | The Jira webhook is authenticated by a secret in the URL path, and the check can be disabled by a setting | CWE-598, CWE-306 Missing Authentication for Critical Function | Manual; custom Semgrep rules (3 hits) | **Medium.** The secret is written to proxy access logs that many operations staff can read. Anyone holding it, or anyone at all if the check is disabled, can change finding status without a DefectDojo account, which undermines the integrity of the data the department reports from. |
| M-5 | The authorization middleware allows any request whose URL has no entry in the permission table | CWE-862 Missing Authorization, CWE-636 Not Failing Securely | Manual; custom Semgrep rule (1 hit) | **Medium, latent.** We found no unprotected route in 3.6.0. The risk is on upgrade: a new view that ships without a table entry is open to every logged-in user, and an enterprise that upgrades monthly inherits that exposure without warning. |
| M-6 | Authorization is all-or-nothing per Asset: any authorized user can accept risk, simple risk acceptance has no expiry, and staff status bypasses every access list | CWE-285 Improper Authorization, CWE-269 Improper Privilege Management | Manual; custom Semgrep rule (11 hits) | **Medium.** A developer given access to triage their own application can also accept the risk on its findings, which removes separation of duties from the process our Claim 2 depends on. Staff accounts are in effect global read/write accounts. |
| M-7 | API token expiry and login rate limiting are implemented but disabled by default | CWE-613 Insufficient Session Expiration, CWE-307 Improper Restriction of Excessive Authentication Attempts | Manual; Semgrep community rule and custom rule | **Medium.** Pipeline tokens live in CI secret stores and build logs. On a default install a leaked token works forever, and password guessing against the login page and API is not throttled. Both are fixed by configuration. |
| M-8 | Secure cookies, HTTPS redirect, and HSTS are off in the shipped defaults | CWE-1188 Insecure Default Initialization, CWE-614 Sensitive Cookie Without 'Secure' Attribute | Manual; custom Semgrep rule (10 hits) | **Medium.** A deployment built from the stock settings exposes session cookies on any plain-HTTP request. The risk depends entirely on whether the deploying team knows to change the settings. |
| M-9 | Webhook responses echo request content with a `text/html` content type | CWE-79 Cross-site Scripting | Semgrep community rule; manual | **Low.** Not practically reachable from a browser; a one-line hardening change. |

### What the scanning showed overall

- **The serious weaknesses are in design and configuration, not in injection-style coding errors.** Our checklist included SQL injection (CWE-89), XSS (CWE-79), unrestricted upload (CWE-434), and XXE (CWE-611). We found the code well defended against all four: queries are parameterized, XML is parsed with `defusedxml`, archives go through a zip-bomb guard, and uploads are size-limited. The findings that carry risk are missing audit coverage, a plaintext secret, a fail-open lookup, and insecure defaults.
- **Automated scanning with general-purpose rules was weak at finding those.** The Semgrep community rules returned 19 security results in scope, of which 15 were false positives and 3 were low or configuration-level true positives. The project-specific rules we wrote from our assurance cases returned 54 results and located eight of the nine findings above (all except M-3). The tool was most useful once we knew what to ask it.
- **Two earlier conclusions changed.** Token expiry now exists in OSS (we had recorded that it did not), and deleting findings now requires staff status (we had recorded that any authorized user could delete). Both corrections are documented in Part 1, Section 3, and both move evidence for Claims 1 and 2 from "requires additional effort" to "available with configuration."
- **Most of the risk is reducible by the deploying organization.** M-7 and M-8 are closed by environment variables, and M-4 and M-6 are substantially reduced by configuration and account-management practice. M-1, M-2, M-3, and M-5 need code changes upstream, which is where our planned contributions are aimed.

## 2. Planned contributions to the upstream project

None of the items below has been submitted yet. They are listed in the order we intend to pursue them, which is also the order of least to most review effort for the maintainers.

| # | Contribution | Type | Addresses | Origin | Status |
|---|---|---|---|---|---|
| 1 | **OS Security Hardening Checklist**: a single documentation page, linked from *Installation* and *Running in Production*, that gathers the settings an operator must change (secrets, TLS and HSTS, secure cookies, rate limiting, API token expiry, Jira least privilege, audit retention). The code review adds two items to the draft from our Requirements assignment: set `DD_API_TOKEN_DEFAULT_EXPIRY_DAYS` because the default is "never," and never enable `disable_jira_webhook_secret`. | Documentation | M-7, M-8, parts of M-4 and M-6 | Requirements assignment, Part 2 | Planned; draft outline exists in our Requirements document |
| 2 | **Audit access-list changes**: register the `Product.authorized_users` and `Product_Type.authorized_users` through tables with pghistory, following the pattern `dojo/auditlog/services.py` already uses for `Finding.reviewers`, with a migration and a unit test in `unittests/test_auditlog.py`. | Code change | M-1 | Assurance Case assignment (R4.2), confirmed in Threat Modeling and this review | Planned; open an issue first to request the `enhancement-approved` label |
| 3 | **Audit Jira and System Settings changes**: add `JIRA_Instance`, `JIRA_Project`, and `System_Settings` to the tracked models, excluding the `password` and `jira_webhook_secret` columns. | Code change | M-3 | Assurance Case assignment (R5.5), confirmed here | Planned; proposed in the same issue as item 2 since it touches the same function |
| 4 | **Route-coverage test for the authorization middleware**: a unit test that fails when a UI URL name is neither in `URL_PERMISSIONS` nor in an explicit list of intentionally unmapped routes. This catches a missing check at CI time without changing runtime behavior, so it is lower risk for maintainers than switching the middleware to deny by default. | Code change (test only) | M-5 | This review | Planned |
| 5 | **Report the design weaknesses**: encrypting the Jira credential with the existing `dojo_crypto_encrypt` helper (M-2) and moving the webhook secret out of the URL path (M-4) are larger design changes than we can deliver in this course. We will report them to the maintainers with our analysis and suggested direction. | Communication | M-2, M-4 | Threat Modeling assignment and this review | Planned |
| 6 | **Two small hardening fixes**: set `content_type="text/plain"` on the webhook response helper (M-9) and read `form.cleaned_data` instead of `request.POST` in `remediation_date`. | Code change | M-9 and one Semgrep true positive | This review | Planned; suitable as a first pull request |

**How we will submit.** Per DefectDojo's `CONTRIBUTING.md`, pull requests target the `dev` branch, must pass the test suite and `ruff`, and model changes need a migration. Documentation changes do not need pre-approval; code enhancements (items 2 to 4) need an issue with the `enhancement-approved` label before work starts. For item 5, DefectDojo's `SECURITY.md` asks that security issues be reported through its HackerOne program and not in public issues. The plaintext credential and the path secret are visible in the public source, but we will ask the maintainers through that channel how they want them handled before opening anything public.

**What we are keeping in our own repository.** The twelve custom Semgrep rules in `docs/code-review/semgrep/team5-defectdojo-rules.yml` are specific to our assurance cases. We do not plan to propose them upstream, but an adopting organization could re-run them on each DefectDojo upgrade as regression evidence.

## 3. Team GitHub repository

**Repository:** [github.com/creepysmilejpg/SWADjangoProject](https://github.com/creepysmilejpg/SWADjangoProject) ([issues](https://github.com/creepysmilejpg/SWADjangoProject/issues), [project board](https://github.com/creepysmilejpg/SWADjangoProject/projects), [commit history](https://github.com/creepysmilejpg/SWADjangoProject/commits/main))

Work for this assignment was tracked as issues on the repository's Project Board. The commit history shows who delivered each part:

| Task | Owner | Artifacts |
|---|---|---|
| Code review strategy, scope, CWE checklist, and tool selection | Chandler Crist | Part 1, Sections 1 and 2 of this document |
| Manual code review of the scoped modules | Alex Bahwawsi | Part 1, Section 3 |
| Semgrep scanning, custom rules, and triage of results | Alex Bahwawsi | Part 1, Section 4; `docs/code-review/semgrep/` |
| Summary of findings and planned contributions | Alex Bahwawsi | Part 2, Sections 1 and 2 |
| Individual reflections | All members | Part 2, Section 4 |

## 4. Reflection

### Individual reflections

**Alex Bahwawsi.** What I learned from this assignment is that a code review is only as good as the questions you bring to it. I ran Semgrep's community rules first and got 209 results, and after triaging the 19 security ones almost all were false positives: the tool flagged an import of an exception class as unsafe XML parsing and a log message as SQL injection. Meanwhile the findings that mattered, like access-list changes leaving no audit record, were things no generic rule looks for. They only showed up because our assurance cases had already told us where the claims could fail, so I knew to open the audit registration code and check whether the through table was in it. The most useful part for me was turning those findings into custom Semgrep rules afterward. Writing a rule forces you to state the weakness precisely enough for a machine to find it, and the result is something we can re-run on the next release instead of a one-time observation. I was also surprised at how much had changed since our earlier assignments. Authorization had moved out of the views into a middleware, and token expiry had been added, so two things we had written down as facts were no longer true. That taught me to pin a commit and re-verify instead of trusting my own notes.

**Grant Nichter.** *(to be added)*

**Ray Donner.** *(to be added)*

**Chandler Crist.** *(to be added)*

### Team reflection

*(Draft based on the code review itself; to be revised once all individual reflections are in.)*

As a team, the main lesson was that the earlier assignments were what made the code review tractable. DefectDojo's `dojo/` package is far too large to read end to end, and a scanner pointed at all of it produces hundreds of results with no way to rank them. Because the misuse cases, assurance claims, and threat model had already named the functions that mattered and the specific ways each claim could fail, we could scope the review to ten modules and a checklist of ten CWEs, and most of the significant findings were confirmations of rebuttals we had already written.

We also learned where automated scanning helps and where it does not. General-purpose rules were good at giving us confidence that common injection flaws were absent, and poor at finding the design and configuration weaknesses that carry the most risk in our environment. The combination that worked was manual review guided by the assurance cases, followed by project-specific rules to make each finding repeatable. Finally, reviewing a pinned release showed us that an open-source project keeps moving: two of our earlier conclusions had been overtaken by upstream changes, which is a reminder that evidence for an assurance case has an expiry date and has to be re-collected on every upgrade.
