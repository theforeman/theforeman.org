---
layout: security
title: Security
---

## Security Policy

### Reporting a security vulnerability

The Foreman project takes security issues seriously and welcomes responsible disclosure from researchers discovering vulnerabilities in Foreman. Please report suspected vulnerabilities by email to [foreman-security@googlegroups.com](mailto:foreman-security@googlegroups.com).
This is a private address for the Foreman security team. Please do not copy Red Hat Product Security (secalert) on your report; the Foreman security team will share relevant information with them as needed.
Please do not report vulnerabilities through public issues, pull requests, forums, or social media.

If the issue relates to a particular plugin, mention the plugin in the email so the report can be routed to the most authoritative source.

The Foreman project treats newly reported issues as private while they are evaluated.
Please allow the security team to assess and coordinate a fix before sharing the details publicly.

### What to include

To help the team assess and reproduce the issue, include as much of the following as you can:

- **Title:** A concise summary of the vulnerability.
- **Impacted project or component:** Include a link or identify the Foreman component or plugin involved.
- **Reporter details:** Your name or handle and affiliation, if you would like to be credited.
- **Vulnerability description:** Technical details and the potential impact.
- **Affected versions:** Known affected versions and, if known, the first fixed version.
- **Reproduction steps:** A minimal example or steps to reproduce the issue.
- **Impact assessment:** Any known prerequisites, exploit scenarios, or severity considerations.
- **Suggested fix:** A proposed remediation, if you have one.
- **Disclosure status:** Whether the issue has been shared elsewhere or published, and any plans for disclosure.

### Response and disclosure

The Foreman team will endeavour to resolve high-severity issues in the current stable release and lower-severity issues in the next release.
The project does not publish a guaranteed response time.

After evaluation, low- and medium-severity issues may be made public.
High-severity issues are handled under an embargo while a fix is prepared.
When a release containing a fix is available to users, the issue will be announced on the [Foreman security page](https://theforeman.org/security.html) and in the **Release Announcements** category of the Foreman community forums.
If you would like to be credited, please let us know when you report the issue.

### Supported releases and backports

The Foreman project supports two releases at a time: N and N-1.
High-severity issues may also be fixed in the previous release if it was only recently superseded.
Security fixes for unsupported releases are not guaranteed.

## Security advisories

All security advisories made for Foreman are listed below with their corresponding [CVE identifier](https://cve.mitre.org/).

* [CVE-2026-86322: Personal access token authorization bypass](security.html#2026-86322)
* [CVE-2026-86323: Mail notification authorization flaws](security.html#2026-86323)
* [CVE-2026-86324: Unauthorized SSH key creation for another user](security.html#2026-86324)
* [CVE-2026-79654: Katello: missing content view authorization in history API exposes cross-organization existence](security.html#2026-79654)
* [CVE-2026-12405: Foreman Remote Execution: command injection via effective_user](security.html#2026-12405)
* [CVE-2026-12423: Foreman: provisioning token validation flaw](security.html#2026-12423)
* [CVE-2026-12540: Foreman: command injection in foreman-rake errors:fetch_log](security.html#2026-12540)
* [CVE-2026-12541: Foreman: command injection in foreman-rake database tasks](security.html#2026-12541)
* [CVE-2026-12542: Foreman: command injection in foreman-tail](security.html#2026-12542)
* [CVE-2026-12544: Foreman: SSTI and unsafe deserialization in foreman-rake configuration](security.html#2026-12544)
* [CVE-2026-12545: Hammer CLI: editor command injection](security.html#2026-12545)
* [CVE-2026-56097: Katello: SQL injection in Registry Proxy labels](security.html#2026-56097)
* [CVE-2026-56098: Katello: Registry Proxy authorization bypass](security.html#2026-56098)
* [CVE-2026-96658: Foreman: Safemode bypass leading to RCE](security.html#2026-96658)
* [CVE-2026-96659: Foreman: excessive Viewer permissions on preview](security.html#2026-96659)
* [CVE-2026-12515: Katello: missing repository authorization in content_uploads exposes cross-product content existence](security.html#2026-12515)
* [CVE-2026-5136: Privilege escalation via usergroup role assignment manipulation](security.html#2026-5136)
* [CVE-2026-5142: Cross-tenant private SSH key disclosure via taxonomy scoping bypass](security.html#2026-5142)
* [CVE-2026-5135: Unauthorized modification of host configurations via broken access control](security.html#2026-5135)
* [CVE-2026-5138: Information disclosure via improper validation of nested request parameters](security.html#2026-5138)
* [CVE-2026-1961: Remote Code Execution via command injection in WebSocket proxy](security.html#2026-1961)
* [CVE-2025-10622: OS command injection via ct_location and fcct_location parameters](security.html#2025-10622)
* [CVE-2025-9572: Information disclosure via GraphQL resolver taxonomy scoping bypass](security.html#2025-9572)
* [CVE-2024-7923: Authentication bypass in Pulpcore](security.html#2024-7923)
* [CVE-2024-7012: Authentication bypass in Foreman](security.html#2024-7012)
* [CVE-2023-4886: World readable tomcat server.xml contains passwords](security.html#2023-4886)
* [CVE-2022-4130: Blind SSRF via Referer header](security.html#2022-4130)
* [CVE-2022-3874: OS command injection via ct_command and fcct_command](security.html#2022-3874)
* [CVE-2021-3584: Remote code execution through Sendmail configuration](security.html#2021-3584)
* [CVE-2021-20256: BMC controller credential leak via API](security.html#2021-20256)
* [CVE-2021-20259: Proxmox compute resource password leak](security.html#2021-20259)
* [CVE-2021-3413: Azure compute resource secret_key leak](security.html#2021-3413)
* [CVE-2020-14335: World readable dhcp OMAPI secret](security.html#2020-14335)
* [CVE-2020-14380: Users can gain elevated rights when logging in with SSO accounts](security.html#2020-14380)
* [CVE-2020-14334: World readable cache directory on RPM installs](security.html#2020-14334)
* [CVE-2019-14825: Registry credentials are captured in plain text in dynflow task during repository discovery](security.html#2019-14825)
* [CVE-2019-10198: Information disclosure in foreman tasks plugin](security.html#2019-10198)
* [CVE-2019-3845: Lack of access control around Qpid message broker](security.html#2019-3845)
* [CVE-2019-3893: Compute resource credentials exposed during deletion on API](security.html#2019-3893)
* [CVE-2018-14664: Persisted XSS on all pages that use breadcrumbs](security.html#2018-1097)
* [CVE-2018-1097: oVirt credetials exposed by power API](security.html#2018-1097)
* [CVE-2018-1096: SQL injection on dashboard](security.html#2018-1096)
* [CVE-2017-15100: Stored XSS in fact charts](security.html#2017-15100)
* [CVE-2017-7535: Stored XSS when assigning unassigned hosts to organization/location](security.html#2017-7535)
* [CVE-2017-7505: User scoped in organization with permissions for user management can manage administrators that are not assigned to any organization](security.html#2017-7505)
* [CVE-2017-2672: audit log stores plain text compute resource image passwords](security.html#2017-2672)
* [CVE-2017-2667: Hammer CLI does not verify server SSL certificate](security.html#2017-2667)
* [CVE-2016-9593: foreman-debug collects sensitive data](security.html#2016-9593)
* [CVE-2016-8639: settings dropdown menus may run stored XSS in org/location name](security.html#2016-8639)
* [CVE-2016-8634: organizations/locations wizard may run stored XSS in name](security.html#2016-8634)
* [CVE-2016-7078: user with no organizations or locations can see all resources](security.html#2016-7078)
* [CVE-2016-7077: information disclosure from association lists shown without authorization](security.html#2016-7077)
* [CVE-2016-6320: network interface device identifiers may contain stored XSS on host form](security.html#2016-6320)
* [CVE-2016-6319: Foreman form helpers do not escape JS when rendering label](security.html#2016-6319)
* [CVE-2016-5390: API host interfaces data not restricted by view_hosts filters](security.html#2016-5390)
* [CVE-2016-4995: information disclosure through unauthorized template previews](security.html#2016-4995)
* [CVE-2016-4475: Privilege escalation in Organization and Locations API and UI](security.html#2016-4475)
* [CVE-2016-4451: Privilege escalation through Organization and Locations API](security.html#2016-4451)
* [CVE-2016-3728: remote code execution in smart proxy TFTP API](security.html#2016-3728)
* [CVE-2016-3693: application information leakage through templates](security.html#2016-3693)
* [Ruby code execution via Discovery settings](security.html#2016-discovery-settings)
* [CVE-2016-2100: private bookmarks can be viewed and edited](security.html#2016-2100)
* [CVE-2015-7518: parameter information popup allows stored XSS](security.html#2015-7518)
* [SQL injection via facts search terms](security.html#2015-facts-sql)
* [CVE-2015-5282: parameter hide checkbox allows stored XSS during change](security.html#2015-5282)
* [CVE-2015-5246: Active Directory login works with old password after change](security.html#2015-5246)
* [CVE-2015-5233: reports show/destroy not restricted by host authorization](security.html#2015-5233)
* [CVE-2015-5152: require_ssl does not enforce HTTPS on API](security.html#2015-5152)
* [CVE-2015-3235: edit_users permission allows changing of admin passwords](security.html#2015-3235)
* [CVE-2015-3199: Discovery: auto provision rule not enforcing org/locations](security.html#2015-3199)
* [CVE-2015-3155: session cookie set without secure flag on HTTPS](security.html#2015-3155)
* [CVE-2015-1844: users are not restricted to organizations/locations](security.html#2015-1844)
* [CVE-2015-1816: SSL certificate not verified on LDAP connections](security.html#2015-1816)
* [CVE-2014-3691: SSL certificate verification bypass in smart proxy](security.html#2014-3691)
* [CVE-2014-3653: stored cross site scripting (XSS) in template previews](security.html#2014-3653)
* [CVE-2014-3590: user logout vulnerable to CSRF](security.html#2014-3590)
* [CVE-2014-3531: stored cross site scripting (XSS) in operating system names](security.html#2014-3531)
* [CVE-2014-3492: stored cross site scripting (XSS) in YAML preview](security.html#2014-3492)
* [CVE-2014-3491: stored cross site scripting (XSS) in notification dialogs](security.html#2014-3491)
* [CVE-2014-0007: TFTP boot file fetch API permits remote code execution](security.html#2014-0007)
* [CVE-2014-0208: stored cross site scripting (XSS) in search auto-completion](security.html#2014-0208)
* [CVE-2014-0192: provisioning template previews are world-readable](security.html#2014-0192)
* [CVE-2014-0135: Kafo leaves world-readable default_values.yaml file](security.html#2014-0135)
* [CVE-2014-0090: session fixation, new session IDs are not generated on login](security.html#2014-0090)
* [CVE-2014-0089: stored cross site scripting (XSS) on 500 error page](security.html#2014-0089)
* [CVE-2013-4386: SQL injection in host/host group parameter overrides](security.html#2013-4386)
* [CVE-2013-4182: hosts API privilege escalation](security.html#2013-4182)
* [CVE-2013-4180: DoS via hosts controller input conversion](security.html#2013-4180)
* [CVE-2013-2121: bookmarks remote code execution](security.html#2013-2121)
* [CVE-2013-2113: admin user creation, privilege escalation](security.html#2013-2113)
* [CVE-2013-0210: Arbitrary command execution risk in Foreman proxy](security.html#2013-0210)
* [CVE-2013-0187: XMLHttpRequest bypasses authorization](security.html#2013-0187)
* [CVE-2013-0174: exposed hashed root passwords can be retrieved by unauthenticated remote users](security.html#2013-0174)
* [CVE-2013-0173: insecure fixed salt "foreman" for passwords](security.html#2013-0173)
* [CVE-2013-0171: import allows unauthenticated YAML uploads/parsing leading to arbitrary code execution](security.html#2013-0171)
* [CVE-2012-5648: SQL injection through search mechanism](security.html#2012-5648)
* [CVE-2012-5477: world writable files in proxy](security.html#2012-5477)

### Disclosure details

#### <a id="2026-86322"></a>CVE-2026-86322: Personal access token authorization bypass

An authenticated user with `create_personal_access_tokens` permission could create a personal access token for another user through the user-scoped API. The token could then be used to authenticate as that user, potentially taking over an administrator account.

* Severity: High (CVSS 3.1 score 8.8)
* [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-86322) and [Red Hat advisory](https://access.redhat.com/security/cve/CVE-2026-86322)
* Redmine issue: [#40032](https://projects.theforeman.org/issues/40032)
* Discovered by [Sandipan Roy](mailto:bytehackr@redhat.com).

#### <a id="2026-86323"></a>CVE-2026-86323: Mail notification authorization flaws

Insufficient authorization checks in the user-scoped mail notification API could expose another user's notification settings, including mail queries. Where write permissions applied, a user could also create or change another user's notification settings even after access was denied.

* Severity: Medium (CVSS 3.1 score 4.3)
* [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-86323) and [Red Hat advisory](https://access.redhat.com/security/cve/CVE-2026-86323)
* Redmine issue: [#40033](https://projects.theforeman.org/issues/40033)
* Discovered by [Sandipan Roy](mailto:bytehackr@redhat.com) and [Tej Rathi](mailto:trathi@redhat.com).

#### <a id="2026-86324"></a>CVE-2026-86324: Unauthorized SSH key creation for another user

An authenticated user with `create_ssh_keys` permission could add their public SSH key to another user's account through the user-scoped API. The key could then be installed on hosts provisioned by that user, potentially giving the attacker SSH access to those hosts.

* Severity: Medium (CVSS 3.1 score 4.3)
* [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-86324) and [Red Hat advisory](https://access.redhat.com/security/cve/CVE-2026-86324)
* Redmine issue: [#40034](https://projects.theforeman.org/issues/40034)
* Discovered by [Sandipan Roy](mailto:bytehackr@redhat.com) and [Tej Rathi](mailto:trathi@redhat.com).

#### <a id="2026-79654"></a>CVE-2026-79654: Katello: missing content view authorization in history API exposes cross-organization existence

In Katello, a content view history API-endpoint where insufficient authorization checks in the ContentViewHistoriesController allowed users to query content information for content views outside the organization the user was authorized for. An authenticated attacker could exploit this issue to determine whether specific content exists within content views that should otherwise be inaccessible. This issue does not allow unauthorized modification, import, or publication of content.

* Affects all Katello versions at or above version 2.4.0.
* Fix to be released in Katello 5.1.
* Redmine issue: [#39701](https://projects.theforeman.org/issues/39701)
* GitHub PR [#11847](https://github.com/Katello/katello/pull/11847)

#### <a id="2026-12405"></a>CVE-2026-12405: Foreman Remote Execution: command injection via effective_user

An authenticated user with permission to execute job templates can inject
commands through the overridable `effective_user` parameter during job
invocation. Improper input handling allows command execution with the
execution user's privileges on managed hosts.

* Affects Foreman Remote Execution 0.1.2–16.6.5, 16.7.0, 17.0.0–17.2.1, and 18.0.0
* CVSS: 8.8, `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`; vendor severity: Important
* CWE: CWE-78
* Fix released in Foreman Remote Execution 18.0.1, 17.2.2, and 16.6.6
* Redmine issue: [#39836](https://projects.theforeman.org/issues/39836)
* GitHub PR [1072](https://github.com/theforeman/foreman_remote_execution/pull/1072)

#### <a id="2026-12423"></a>CVE-2026-12423: Foreman: provisioning token validation flaw

An unauthenticated request can reach build-host provisioning through an IP/MAC
fallback when no valid provisioning token is supplied. The fallback is
reachable in token-enabled Red Hat-family provisioning configurations and can
expose provisioning data.

* Affects Foreman 1.1 through 3.19.1, and 5.0.0
* CVSS: 7.5, `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`; vendor severity: Important
* CWE: CWE-306
* Fix released in Foreman 3.19.2 and 5.0.1
* Redmine issue: [#39837](https://projects.theforeman.org/issues/39837)
* GitHub PR [11310](https://github.com/theforeman/foreman/pull/11310)

#### <a id="2026-12540"></a>CVE-2026-12540: Foreman: command injection in foreman-rake errors:fetch_log

A user allowed to run the restricted `foreman-rake` log task can cause command
execution through its request identifier parameter. Unsafe shell handling can
compromise the Foreman server.

* Affects Foreman 2.2.0 through 3.19.1, and 5.0.0
* CVSS: 8.2, `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H`; vendor severity: Important
* CWE: CWE-78
* Fix released in Foreman 3.19.2 and 5.0.1
* Redmine issue: [#39838](https://projects.theforeman.org/issues/39838)
* GitHub PR [11310](https://github.com/theforeman/foreman/pull/11310)

#### <a id="2026-12541"></a>CVE-2026-12541: Foreman: command injection in foreman-rake database tasks

A user allowed to run restricted `foreman-rake` database tasks can cause
command execution through file path parameters. Unsafe shell handling can
compromise the Foreman server and its database.

* Affects Foreman 1.5.0 through 3.19.1, and 5.0.0
* CVSS: 8.2, `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H`; vendor severity: Important
* CWE: CWE-78
* Fix released in Foreman 3.19.2 and 5.0.1
* Redmine issue: [#39839](https://projects.theforeman.org/issues/39839)
* GitHub PR [11310](https://github.com/theforeman/foreman/pull/11310)

#### <a id="2026-12542"></a>CVE-2026-12542: Foreman: command injection in foreman-tail

A local user with access to `foreman-tail` can inject commands because user
input is evaluated unsafely. Successful exploitation allows arbitrary command
execution on the Foreman server.

* Affects Foreman 1.5.0 through 3.19.1, and 5.0.0
* CVSS: 5.3, `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:L/A:L`; vendor severity: Moderate
* CWE: CWE-78
* Fix released in Foreman 3.19.2 and 5.0.1
* Redmine issue: [#39840](https://projects.theforeman.org/issues/39840)
* GitHub PR [11310](https://github.com/theforeman/foreman/pull/11310)

#### <a id="2026-12544"></a>CVE-2026-12544: Foreman: SSTI and unsafe deserialization in foreman-rake configuration

An attacker who can influence Foreman configuration can trigger server-side
template evaluation or unsafe deserialization during `foreman-rake` startup,
leading to code execution in a privileged service context.

* Affects Foreman 1.0 through 3.19.1, and 5.0.0; the ERB execution path starts
  at 1.15.0
* CVSS: 7.7, `CVSS:3.1/AV:L/AC:L/PR:H/UI:R/S:C/C:H/I:H/A:H`; vendor severity: Important
* CWE: CWE-502
* Fix released in Foreman 3.19.2 and 5.0.1
* Redmine issue: [#39841](https://projects.theforeman.org/issues/39841)
* GitHub PR [11310](https://github.com/theforeman/foreman/pull/11310)

#### <a id="2026-12545"></a>CVE-2026-12545: Hammer CLI: editor command injection

A local attacker who can influence Hammer CLI's editor configuration can cause
commands to execute when a user invokes the affected editor flow. If Hammer CLI
runs with elevated privileges, this can result in privilege escalation.

* Affects Hammer CLI 0.15.1 through 3.19.0, and 5.0.0
* CVSS: 6.7, `CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H`; vendor severity: Moderate
* CWE: CWE-78
* Fix released in Hammer CLI 5.0.1 and 3.19.1
* Redmine issue: [#39842](https://projects.theforeman.org/issues/39842)
* GitHub PR [407](https://github.com/theforeman/hammer-cli/pull/407)

#### <a id="2026-56097"></a>CVE-2026-56097: Katello: SQL injection in Registry Proxy labels

An authenticated low-privilege user can inject SQL through Katello Registry
Proxy label parameters because input is interpolated into database queries
without sufficient sanitization. This can expose data across authorization
boundaries.

* Affects Katello 4.13.0 through 4.21.1.1, and 5.0.0
* CVSS: 6.5, `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N`; vendor severity: Moderate
* CWE: CWE-89
* Fix released in Katello 5.0.1 and 4.21.2; master contains the fix
* Redmine issue: [#39843](https://projects.theforeman.org/issues/39843)
* GitHub PR [11887](https://github.com/Katello/katello/pull/11887)

#### <a id="2026-56098"></a>CVE-2026-56098: Katello: Registry Proxy authorization bypass

An authenticated low-privilege user can bypass Registry Proxy authorization
checks and enumerate organizations and products through response differences.

* Affects Katello 4.13.0 through 4.21.1.1, and 5.0.0
* CVSS: 4.3, `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N`; vendor severity: Moderate
* CWE: CWE-203
* Fix released in Katello 5.0.1 and 4.21.2; master contains the fix
* Redmine issue: [#39844](https://projects.theforeman.org/issues/39844)
* GitHub PR [11887](https://github.com/Katello/katello/pull/11887)

#### <a id="2026-96658"></a>CVE-2026-96658: Foreman: Safemode bypass leading to RCE

A low-privilege user permitted to render supplied template content can bypass
Foreman's Safemode restrictions and reach Ruby code execution with Foreman
service privileges.

* Affects Foreman releases bundling Safemode before 2.0.1, including Foreman 3.19.0, 3.19.1, and 5.0.0
* CVSS: 9.9, `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H`; vendor severity: Critical
* CWE: CWE-94
* Fix released in Foreman 3.19.2 and 5.0.1; verify Safemode 2.0.1 or later is installed
* Redmine issue: [#39845](https://projects.theforeman.org/issues/39845)
* GitHub PR [68](https://github.com/theforeman/safemode/pull/68) and dependency update [69](https://github.com/theforeman/safemode/pull/69)

#### <a id="2026-96659"></a>CVE-2026-96659: Foreman: excessive Viewer permissions on preview

The Viewer role can access data through template preview beyond intended
authorization boundaries. In configurations where Safemode is disabled or
bypassed, this can lead to code execution as the Foreman service account.

* Affects Foreman 1.9.0 through 3.19.1, and 5.0.0
* CVSS: 9.1, `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:L`; vendor severity: Important
* CWE: CWE-267
* Fix released in Foreman 3.19.2 and 5.0.1
* Redmine issue: [#39846](https://projects.theforeman.org/issues/39846)
* GitHub PR [11310](https://github.com/theforeman/foreman/pull/11310)

#### <a id="2026-12515"></a>CVE-2026-12515: Katello: missing repository authorization in content_uploads exposes cross-product content existence

In Katello, a content upload functionality where insufficient authorization checks in the ContentUploadsController allowed users with the edit_products permission to query content information for repositories outside the products they were authorized to manage. An authenticated attacker could exploit this issue to determine whether specific content exists within repositories that should otherwise be inaccessible. This issue does not allow unauthorized modification, import, or publication of content.

* Affects all Katello versions at or above version 2.4.0.
* Fix to be released in Katello 5.0 and Katello 4.21.1.
* Redmine issue: [#39440](https://projects.theforeman.org/issues/39440)
* GitHub PR [#11786](https://github.com/Katello/katello/pull/11786)

#### <a id="2026-5136"></a>CVE-2026-5136: Privilege escalation via usergroup role assignment manipulation

A privilege escalation vulnerability was found in Foreman's usergroup management. The Usergroup model does not validate whether the calling user is permitted to assign the specified roles, unlike the User model which enforces `ensure_roles_not_escalated`. A user with `create_usergroups` or `edit_usergroups` permission can attach arbitrary roles (including "System admin") to a usergroup via the API, add themselves as a member, and inherit those elevated privileges.

* Affects all Foreman versions
* Fix released in Foreman 3.18.2, 3.19.1
* Redmine issue [#39478](https://projects.theforeman.org/issues/39478)
* GitHub PR [#11066](https://github.com/theforeman/foreman/pull/11066)

#### <a id="2026-5142"></a>CVE-2026-5142: Cross-tenant private SSH key disclosure via taxonomy scoping bypass

A broken access control vulnerability was found in Foreman's `KeyPairsController#show` action. The `show` action is excluded from the `find_compute_resource` callback that enforces taxonomy scoping on all other key pair actions. This allows an authenticated user with the `view_keypairs` permission (included in the built-in Viewer role) to download the full PEM private key of any compute resource by database ID, bypassing organization and location boundaries.

* Affects all Foreman versions since 1.15.0
* Fix released in Foreman 3.18.2, 3.19.1
* Redmine issue [#39479](https://projects.theforeman.org/issues/39479)
* GitHub PR [#11069](https://github.com/theforeman/foreman/pull/11069)

#### <a id="2026-5135"></a>CVE-2026-5135: Unauthorized modification of host configurations via broken access control

A broken access control vulnerability was found in Foreman's handling of lookup value overrides. When lookup values are submitted as nested attributes during host or hostgroup updates, the `match` field is permitted and applied without ownership validation. A user with host-edit rights can retarget an existing lookup value override to point at a different host, injecting configuration values into hosts they are not authorized to edit. The injected values are served by the ENC/classification pipeline.

* Affects all Foreman versions
* Fix released in Foreman 3.18.2, 3.19.1
* Redmine issue [#39480](https://projects.theforeman.org/issues/39480)
* GitHub PR [#11072](https://github.com/theforeman/foreman/pull/11072)

#### <a id="2026-5138"></a>CVE-2026-5138: Information disclosure via improper validation of nested request parameters

An information disclosure vulnerability was found in Foreman's `taxonomy_scope` controller method. The method loads organization and location IDs from nested request parameters via `find_by_id` without checking the user's taxonomy membership, overriding the validated context set by `set_taxonomy`. An authenticated user with host-edit permissions can supply a foreign organization ID in nested parameters to scope AJAX queries to a tenant they do not belong to, leaking infrastructure metadata such as domains, subnets, and IP availability across organization boundaries.

* Affects all Foreman versions since 1.7.0
* Fix released in Foreman 3.18.2, 3.19.1
* Redmine issue [#39481](https://projects.theforeman.org/issues/39481)
* GitHub PR [#11075](https://github.com/theforeman/foreman/pull/11075)

#### <a id="2026-1961"></a>CVE-2026-1961: Remote Code Execution via command injection in WebSocket proxy

A command injection vulnerability was found in Foreman's WebSocket proxy implementation. The vulnerability occurs when constructing shell commands using unsanitized hostname values from compute resource providers (VMware vSphere, Libvirt, etc.). An attacker operating a malicious compute resource server can achieve remote code execution on the Foreman server when an administrator accesses VM console functionality.

* Affects Foreman up to and including 3.18.0
* Fix released in Foreman 3.18.1, 3.17.2, 3.16.3
* Redmine issue [#39121](https://projects.theforeman.org/issues/39121)
* GitHub PR [10921](https://github.com/theforeman/foreman/pull/10921)

#### <a id="2025-10622"></a>CVE-2025-10622: OS command injection via ct_location and fcct_location parameters

A command injection vulnerability was found in Foreman. Although a whitelist for CoreOS Transpiler Command
and Fedora CoreOS Transpiler Command is implemented, the whitelist is only enforced on the client-side
and is not validated on the server-side. This allows an authenticated user with `edit_settings` permissions
to modify the `ct_location` and `fcct_location` parameters to achieve arbitrary command execution on the
underlying operating system and bypass safe mode rendering.

By default, only Foreman super administrators can access settings.

* Affects Foreman 3.12.0 and higher
* Fix released in Foreman 3.16.1, 3.15.1
* Redmine issue [#38885](https://projects.theforeman.org/issues/38885)
* GitHub PR [#10750](https://github.com/theforeman/foreman/pull/10750)

#### <a id="2025-9572"></a>CVE-2025-9572: Information disclosure via GraphQL resolver taxonomy scoping bypass

A vulnerability was found in Foreman where the GraphQL resolver implementation does not apply taxonomy scoping filters.
This allows authenticated users to view location and organizational structure data beyond their authorized scope.

* Affects Foreman 1.22.0 and higher
* Fix released in Foreman 3.16.2, 3.17.0
* Redmine issue [#38913](https://projects.theforeman.org/issues/38913)
* GitHub PR [#10779](https://github.com/theforeman/foreman/pull/10779), [#10778](https://github.com/theforeman/foreman/pull/10778), [#10780](https://github.com/theforeman/foreman/pull/10780)

#### <a id="2024-7923"></a>CVE-2024-7923: Authentication bypass in Pulpcore

An authentication bypass vulnerability has been identified in Pulpcore when
deployed by the Foreman Installer with Gunicorn versions prior to 22.0.

This issue arises from the way Apache is configured to do certificate authentication and
pass this information to the Gunicorn backend,
without unsetting all headers coming from a possibly malicious client.

* Affects Katello 4.0.0 and higher
* Fix released in Foreman 3.10.1, 3.11.2, 3.12.0
* GitHub PR [puppet-pulpcore#357](https://github.com/theforeman/puppet-pulpcore/pull/357)

#### <a id="2024-7012"></a>CVE-2024-7012: Authentication bypass in Foreman

An authentication bypass vulnerability has been identified in Foreman when
deployed by the Foreman Installer with External Authentication.

This issue arises from the way Apache is configured to do certificate authentication and
pass this information to the Puma backend,
without unsetting all headers coming from a possibly malicious client.

* Affects Foreman 2.2.0 and higher
* Fix released in Foreman 3.10.1, 3.11.2, 3.12.0
* GitHub PR [puppet-foreman#1181](https://github.com/theforeman/puppet-foreman/pull/1181)

#### <a id="2023-4886"></a>CVE-2023-4886: World readable tomcat server.xml contains passwords

The world readable file `/etc/tomcat/server.xml` contains passwords for the keystore and truststore.
The actual stores are limited by file permissions, but `server.xml` should also be limited.

* Affects Katello
* Fix released in Foreman 3.8.0
* Redmine issue [#36760](https://projects.theforeman.org/issues/36760)

#### <a id="2022-4130"></a>CVE-2022-4130: Blind SSRF via Referer header

A blind site-to-site request forgery vulnerability was found in Satellite server.
It is possible to trigger an external interaction to an attacker's server by modifying the Referer header in an HTTP request of specific resources in the server.

* Affects Foreman
* Fix released in Foreman 3.8.0
* Redmine issue [#36768](https://projects.theforeman.org/issues/36768)

#### <a id="2022-3874"></a>CVE-2022-3874: OS command injection via ct_command and fcct_command

`ct_command` and `fcct_command` settings, available via Administer - Settings, both accept arbitrary
strings as the command name and calling CoreOS templates will execute those commands as the user Foreman runs under.
By default, only Foreman super administrator can access settings.

* Affects Foreman 3.2.0 and higher
* Fix released in Foreman 3.8.0
* Redmine issue [#36759](https://projects.theforeman.org/issues/36759)

#### <a id="2021-3584"></a>CVE-2021-3584: Remote code execution through Sendmail configuration

Sendmail location and arguments, available via Administer - Settings, both accept arbitrary strings and pass them into shell.
By default, only Foreman super administrator can access settings.

* Affects Foreman 1.15.0 and higher
* Fix released in Foreman 2.4.1, 2.5.1 and 3.0.0
* Redmine issue [#32753](https://projects.theforeman.org/issues/32753)

#### <a id="2021-20256"></a>CVE-2021-20256: BMC controller credential leak via API

A password leak was identified on Foreman which will expose BMC password in plaintext through the host API.

* Affects Foreman 1.4.0 and higher
* Fix released in Foreman 2.5.0
* Redmine issue [#31937](https://projects.theforeman.org/issues/31937)

#### <a id="2021-20259"></a>CVE-2021-20259: Proxmox compute resource password leak

Proxmox compute resource credentials (`password`) were visible to any user with `view_compute_resource` permission in the API under `/api/compute_resources/` and `/api/compute_resources/:id/`.

* Affects Foreman Fog Proxmox 0.11.0 and higher
* Fix released in Foreman Fog Proxmox 0.13.1 and higher

#### <a id="2021-3413"></a>CVE-2021-3413: Azure compute resource secret_key leak

Azure compute resource credentials (`secret_key`) were visible to any user with `view_compute_resource` permission in the API under `/api/compute_resources/` and `/api/compute_resources/:id/`.

* Affects Foreman Azure RM 2.0.1 and higher
* Fix released in Foreman Azure RM 2.2.0 and higher
* Redmine issue [#31938](https://projects.theforeman.org/issues/31938)

#### <a id="2020-14335"></a>CVE-2020-14335: World readable dhcp OMAPI secret could expose dhcp API access

OMAPI key used to secure dhcp API access could have been read by anyone with access to the hosting system.

*Mitigation:* override `/etc/dhcp/dhcpd.conf` file mode to `0640` and ensure access to the file for user `foreman-proxy` by other means.

On Red Hat based systems, acls are used by default, so you need to only set less permissive mode and you should be set.
On Debian based systems, you need to install acls and set read access to the `/etc/dhcp` directory by acls.
To set correct acls install `acl` package and use `setfacl -R -m u:foreman-proxy:rx /etc/dhcp`.

In case the system may have been accessed locally by an un-trusted user, it may be prudent to change the OMAPI secret for dhcp.

* Affects foreman-proxy installations with dhcp feature protected by `dhcp_key_secret` since Foreman 1.0
* Fix released in Foreman 2.2.0 and 2.1.3 and higher
* Redmine issue [#30489](https://projects.theforeman.org/issues/30489)

#### <a id="2020-14380"></a>CVE-2020-14380: Users can gain elevated rights when logging via external authentication

Users that are authenticated using `external` authentication methods such as Kerberos, OpenID Connect or Apache SSO can gain the rights of an `internal` user. This is possible only when the username of an internal and external user is the same.

- Affects external user authentication since Foreman 1.4
- Fix released in Foreman 2.2.0, 2.1.3 and 2.0.3 and higher
- Redmine issue [#30739](https://projects.theforeman.org/issues/30739)

#### <a id="2020-14334"></a>CVE-2020-14334: World readable cache could expose sensitive settings
Even encrypted settings have their raw values cached. Too permissive mode on cache dir caused, that anyone with access to the hosting system could read this encrypted settings.

*Mitigation:* override `/run/foreman` directory mode to `0750`.
To do so in a manner that survives reboot, update the file `/usr/lib/tmpfiles.d/foreman.conf`.
```
d /run/foreman 0750 foreman foreman -
```
For the change to have effect immediately run `systemd-tmpfiles --create`.

In case the system may have been accessed locally by an un-trusted user, it may be prudent to change any secrets stored in the settings, such as OAuth keys or remote execution passwords.

* Affects RPM installations using file cache since Foreman 1.3
* Fix released in Foreman 2.2.0, 2.1.1 and 2.0.2 and higher
* Redmine issue [#30490](https://projects.theforeman.org/issues/30490)

#### <a id="2019-14825"></a>CVE-2019-14825: Registry credentials are captured in plain text in dynflow task during repository discover
A cleartext password storage issue was discovered in Katello. Registry credentials used during container image discovery were inadvertently logged without being masked. This could expose the registry credentials to other privileged users.

* Affects Katello 3.4 and higher.
* Fix released in Katello 3.14.0 and higher.
* Redmine issue [#27485](https://projects.theforeman.org/issues/27485)

#### <a id="2019-10198"></a>CVE-2019-10198: Authorization bypass in foreman tasks plugin
The Foreman tasks plugin allowed authenticated users to view task details even if they lack the permission to do so. This bypass requires prior knowledge of the task UUID, which can not be easily guessed.

* Affects Foreman tasks 0.7.8 and higher.
* Fix released in Foreman tasks 0.15.7 and higher.
* Redmine issue [#27275](https://projects.theforeman.org/issues/27275)

#### <a id="2019-3845"></a>CVE-2019-3845: Lack of access control around Qpid message broker
Katello installations include the Apache Qpid message broker and dispatch router services. It was found that due to the lack of access permissions around the message broker and router, clients using the katello-agent for package management could invoke QMF (QPid Management Framework) actions against the broker. QMF enables broker settings, queues, exchanges, etc. to be manipulated and those actions could compromise communication between hosts and the server, or allow undesired katello-agent actions to be invoked across clients. This issue was reported by Pavel Moravec.

* Affects Katello 1.4 and higher.
* Fix released with Foreman 1.20.3 (Katello 3.10.1), Foreman 1.21.3 (Katello 3.11.1) and higher.
* Redmine issue [#26571](https://projects.theforeman.org/issues/26571)

#### <a id="2019-3893"></a>CVE-2019-3893: Compute resource credentials exposed during deletion on API

When deleting a compute resource via the API, the API responded with details of the compute resource, including credentials in clear text. Users not able to upgrade should ensure the `delete_compute_resource` permission is not granted to users not trusted with the credentials.

* Affects Foreman 1.1 and higher.
* Fix released with Foreman 1.21.1.
* Redmine issue [#26450](https://projects.theforeman.org/issues/26450)

#### <a id="2018-14664"></a>CVE-2018-14664: Persisted XSS on all pages that use breadcrumbs

If user has the permission to edit resource which attribute is user in the breadcrumbs bar, it's not properly escaped allowing attacker to store code, that will be executed on client side. E.g. create a domain with name test.com, then go to its edit form. See the breadcrumb didn't escape the HTML code.

* Affects Foreman 1.18 and higher
* Fix released with Foreman 1.18.3
* Redmine issue [#25169](https://projects.theforeman.org/issues/25169)

#### <a id="2018-1097"></a>CVE-2018-1097: oVirt credentials exposed by power API

When sending a power action to a host provisioned on an oVirt compute resource, the API responded with details of the compute resource, including credentials in clear text.

* Affects Foreman 1.3 and higher.
* Fix released with Foreman 1.16.1.
* Redmine issue [#22546](https://projects.theforeman.org/issues/22546)

#### <a id="2018-1096"></a>CVE-2018-1096: SQL injection on dashboard

One of the parameters passed when saving dashboard widget positions was not properly escaped, leading to possibility of SQL injection attack. Due to the nature of the query the impact is limited to possible information disclosure and does not allow modifications to the database.

This issue was reported by Martin Povolný of Red Hat.

* Affects Foreman 1.9 and higher.
* Fix released with Foreman 1.16.1.
* Redmine issue [#23028](https://projects.theforeman.org/issues/23028)

#### <a id="2017-15100"></a>CVE-2017-15100: Stored XSS on fact related charts

Facts reported by hosts that contain HTML code in their fact name or value could cause said HTML to be executed by users' browser when hovering over fact distribution charts on the facts page, on the statistic page and on the trends page.

This issue was reported by Roman Mueller.

* Affects Foreman 1.2 and higher.
* Fix released with Foreman 1.16.0
* Redmine issue [#21519](https://projects.theforeman.org/issues/21519)

#### <a id="2017-7535"></a>CVE-2017-7535: Stored XSS when assigning unassigned hosts to organization/location

An organization or location named e.g. `<script>do_evil();</script>` may cause the script to be executed if a user tries to assign selected or all unassigned hosts to said organization or location.

This issue was reported by Sanket Jagtap.

* Affects Foreman 1.1 and higher.
* Fix released with Foreman 1.16.0
* Redmine issue [#20963](https://projects.theforeman.org/issues/20963)

#### <a id="2017-7505"></a>CVE-2017-7505: User scoped in organization with permissions for user management can manage administrators that are not assigned to any organization

User with `*_users` permissions who is assigned to some organization(s) can do all operations granted by these permissions on all administrator user objects. We considered admin to effectively be present in all organizations.

The issue was reported by David Caplan.

* Affects Foreman 1.5 and higher
* Fix released with Foreman 1.15.1
* Redmine issue [#19612](https://projects.theforeman.org/issues/19612)

#### <a id="2017-2672"></a>CVE-2017-2672: audit log stores plain text compute resource image passwords

Compute resource images added/registered in Foreman with username and password credentials will have the password stored in plain text in the audit log. A user with permission to view the audit log can view the password and may gain access to newly provisioned hosts.

This issue was reported by Daniel Kimsey.

* Affects Foreman 1.4 and higher
* Fix released with Foreman 1.15.0-RC2
* Redmine issue [#19169](https://projects.theforeman.org/issues/19169)

#### <a id="2017-2667"></a>CVE-2017-2667: Hammer CLI does not verify server SSL certificate

HTTPS connections initiated by Hammer CLI to the API server do not perform validation of the server SSL/TLS certificate, allowing for a man-in-the-middle attack against the user.

This issue was reported by Tomas Strachota.

* Affects all versions of Hammer CLI
* Fix released in Hammer CLI 0.10.0 (with Foreman 1.15.0)
* Redmine issue [#19033](https://projects.theforeman.org/issues/19033)

#### <a id="2016-9593"></a>CVE-2016-9593: foreman-debug collects sensitive data

It was found that foreman-debug did not obfuscate sensitive information (such as passwords, answer and configuration options) from the foreman-installer log file, allowing a user authorized to access the archives created by foreman-debug to gain access to potentially sensitive information.

This issue was reported by Pavel Moravec.

* Affects Foreman 1.2.0 up to and including 1.14.x
* Fix released with Foreman 1.15.0-RC1
* Redmine issue [#17005](https://projects.theforeman.org/issues/17005)

#### <a id="2016-8639"></a>CVE-2016-8639: settings dropdown menus may run stored XSS in org/location name

If an organization or location is created with a name containing HTML, then the administrator-only Settings page will render the HTML as part of a dropdown menu.

This may permit a stored XSS attack if an organization/location with HTML in the name is created, then an administrator attempts to change the default organization/location settings.

_Mitigation:_ restrict permissions to organization and location creation, use the API or CLI instead to change the default organization/location settings.

_Note:_ this CVE identifier has been assigned retrospectively, to describe a vulnerability that was fixed during a refactoring of the affected code.

This issue was reported by Sanket Jagtap.

* Affects Foreman 1.11.0 to 1.12.4
* Fix released in Foreman 1.13.0
* Redmine issue [#15037](https://projects.theforeman.org/issues/15037)

#### <a id="2016-8634"></a>CVE-2016-8634: organizations/locations wizard may run stored XSS in name

When creating an organization or location in Foreman, if the name contains HTML then the second step of the wizard will render the HTML. This occurs in the alert box on the page.

This may permit a stored XSS attack if an organization/location with HTML in the name is created, then a user is linked directly to this URL.

_Mitigation:_ restrict permissions to organization and location creation, don't follow untrusted links to Foreman.

This issue was reported by Sanket Jagtap.

* Affects Foreman 1.1 and higher
* Fix released in Foreman 1.14.0-RC1
* Redmine issue [#17195](https://projects.theforeman.org/issues/17195)

#### <a id="2016-7078"></a>CVE-2016-7078: user with no organizations or locations can see all resources

A user account that is associated to no organizations or locations is able to view resources from all organizations/locations in the web UI or API, when either the organization or location feature is enabled. The user remains subject to permissions and filters on their assigned roles.

_Mitigation:_ ensure all users are assigned to at least one organization or location, or disable the feature if unused.

This issue was reported by Daniel Lobato Garcia.

* Affects all known Foreman versions
* Fix released in Foreman 1.15.0-RC1
* Redmine issue [#16982](https://projects.theforeman.org/issues/16982)

#### <a id="2016-7077"></a>CVE-2016-7077: information disclosure from association lists shown without authorization

Lists of associated resources, such as operating systems associated to a new architecture, are not restricted to listing resources that the user is authorized to view, when rendering with fewer than six items. The list will show all possible associated resources, disclosing their names.

This issue was reported by Jitendra Yejare.

* Affects Foreman 1.1 and higher, but was first mitigated against in Foreman 1.9.0 for some cases
* Fix released in Foreman 1.14.0-RC1
* Redmine issue [#16971](https://projects.theforeman.org/issues/16971)

#### <a id="2016-6320"></a>CVE-2016-6320: network interface device identifiers may contain stored XSS on host form

Network interface identifiers stored for hosts may contain HTML or JavaScript that allows a stored XSS (cross-site scripting) vulnerability when later viewing the host edit form.

This issue was reported by Sanket Jagtap.

* Affects Foreman 1.8.0 and higher
* Fix released in Foreman 1.12.2
* Redmine issue [#16022](https://projects.theforeman.org/issues/16022)

#### <a id="2016-6319"></a>CVE-2016-6319: Foreman form helpers do not escape JS when rendering label

Label parameter of all form helpers was not escaped allowing XSS (cross-site scripting). The Foreman itself did not contain exploitable code but other plugins that relied on form helpers could be vulnerable. One known vulnerable plugin is Remote Execution. All versions of this plugin are affected.

* Affects Foreman 1.6.0 and higher
* Fix released in Foreman 1.12.2
* Redmine issue [#16024](https://projects.theforeman.org/issues/16024)

#### <a id="2016-5390"></a>CVE-2016-5390: API host interfaces data not restricted by view_hosts filters

Non-admin users with the view_hosts permission containing a filter are able to access API routes beneath "hosts" such as GET /api/v2/hosts/secrethost/interfaces without the filter being taken into account. This allows users to access network interface details (including BMC login details) for any host.

The filter is only correctly used when accessing the main host details (/api/v2/hosts/secrethost). Access to the "nested" routes, which includes interfaces, reports, parameters, audits, facts and Puppet classes, is not authorized beyond requiring any view_hosts permission.

* Affects Foreman 1.10.0 and higher
* Fix released in Foreman 1.12.1 and 1.11.4
* Redmine issue [#15653](https://projects.theforeman.org/issues/15653)

#### <a id="2016-4995"></a>CVE-2016-4995: information disclosure through unauthorized template previews

Users who are logged in with permissions to view some hosts are able to preview provisioning templates for any host by specifying its hostname in the URL, as the specific view_hosts permissions and filters aren't checked.

If the organization or location features are enabled, the user will still be restricted to their associated orgs/locs.

* Affects Foreman 1.11.0 and higher
* Fix released in Foreman 1.12.1 and 1.11.4
* Redmine issue [#15490](https://projects.theforeman.org/issues/15490)

#### <a id="2016-4475"></a>CVE-2016-4475: Privilege escalation in Organization and Locations API and UI

When accessing Foreman as a user limited to specific organization or location, these are not taken into account in the API or parts of the UI. This allows a user to view, edit and delete organizations and locations they are not associated with if they have the requisite permissions.

*Mitigation:* make sure you have filters restricted to organizations or locations when you limit user by assigning them to particular organizations or locations.

* Affects Foreman 1.1 and higher
* Fix released in Foreman 1.12.0-RC3 and 1.11.4
* Redmine issue [#15268](https://projects.theforeman.org/issues/15268)

#### <a id="2016-4451"></a>CVE-2016-4451: Privilege escalation through Organization and Locations API

When accessing Foreman as a user limited to specific organization, if users know other organization id and have unlimited filters they can access/modify other organization data. They just have to set the id as API parameter.

*Mitigation:* make sure you have filters restricted to organizations or locations when you limit user by assigning him particular organization or location.

* Affects Foreman 1.7 and higher
* Fix released in Foreman 1.12.0-RC1 and 1.11.3
* Redmine issue [#15812](https://projects.theforeman.org/issues/15182)

#### <a id="2016-3728"></a>CVE-2016-3728: remote code execution in smart proxy TFTP API

The smart proxy TFTP API is vulnerable to arbitrary remote code execution, as it passes untrusted user input (the PXE template type) to the eval() function causing it to be executed.

Thanks to Lukas Zapletal for reporting the issue.

*Mitigation:* ensure `trusted_hosts` is set in `/etc/foreman-proxy/settings.yml`, HTTPS is in use and `/etc/foreman-proxy/settings.d/tftp.yml` is configured for `https` only (if enabled).

* Affects Foreman 0.2 and higher
* Fix released in Foreman 1.11.2 and 1.10.4
* Redmine issue [#14931](https://projects.theforeman.org/issues/14931)

#### <a id="2016-3693"></a>CVE-2016-3693: application information leakage through templates

A provisioning template containing `inspect` will expose sensitive information about the Rails controller and application when rendered when using Safemode rendering (the default setting). This includes the application secret token, possibly permitting a privilege escalation.

Thanks to Ivan Necas for reporting the issue.

As a precaution, the security token may be regenerated with:

1. `chown foreman /usr/share/foreman/config/initializers/local_secret_token.rb`
1. `foreman-rake security:generate_token`
1. `chown root /usr/share/foreman/config/initializers/local_secret_token.rb`

*Mitigation:* remove edit_provisioning_templates from untrusted users.

* Affects all known Foreman versions
* Fix released in Foreman 1.11.1
* Redmine issue [#14635](https://projects.theforeman.org/issues/14635)

#### <a id="2016-discovery-settings"></a>Ruby code execution via Discovery settings

It is possible to run arbitrary Ruby code entering it on the Administer -
Settings - Discovery and then visiting a discovered host detail page where it
gets rendered.

* Affects Foreman Discovery 4.2.0 to 5.0.1 (gem releases only, rc and nightly builds)
* Discovery plugin 4.1 series (shipped with Foreman 1.10) was *not* affected.
* Fixed in Discovery plugin 5.0.2
* Redmine issue [#14140](https://projects.theforeman.org/issues/14140)

#### <a id="2016-2100"></a>CVE-2016-2100: private bookmarks can be viewed and edited

Bookmarks set to 'private' can be viewed by any user, and edited or deleted by any user granted the edit or destroy_bookmarks permissions.

*Mitigation:* remove edit_bookmarks and destroy_bookmarks from untrusted users, remove private information from bookmark searches.

* Affects Foreman 0.3 and higher
* Fix released in Foreman 1.11.0-RC2 and 1.10.3
* Redmine issue [#13828](https://projects.theforeman.org/issues/13828)

#### <a id="2015-7518"></a>CVE-2015-7518: parameter information popup allows stored XSS

The popup boxes next to global parameters, smart class parameters and smart variables on the host and host group edit forms can allow stored XSS to be executed in the browser from the parameter description etc.

*Mitigation:* do not click on the information popup box next to parameters in the host/group forms, and/or remove permission to edit Puppet classes from untrusted users.

* Affects all known Foreman versions
* Fix released in Foreman 1.10.0
* Redmine issue [#12611](https://projects.theforeman.org/issues/12611)

#### <a id="2015-facts-sql"></a>SQL injection via facts search terms

The search for facts and also hosts by facts is vulnerable to SQL injection by breaking out of quotes in either the fact name or the fact value.

No CVE identifier will be assigned to this vulnerability as it affects only release candidates.

* Affects Foreman 1.10.0-RC1 and higher
* Fix released in Foreman 1.10.0-RC3
* Redmine issue [#12458](https://projects.theforeman.org/issues/12458)

#### <a id="2015-5282"></a>CVE-2015-5282: parameter hide checkbox allows stored XSS during change

The parameter management UI has a checkbox to mark values as hidden to mask them from casual viewing. The checkbox that hides/shows the value fails to handle HTML properly and so is vulnerable to an XSS issue where HTML can be stored in a parameter, and executed by another user if they later tick/untick the hide box.

* Affects Foreman 1.7.0 and higher
* Fix released in Foreman 1.10.0-RC1
* Redmine issue [#11859](https://projects.theforeman.org/issues/11859)

#### <a id="2015-5246"></a>CVE-2015-5246: Active Directory login works with old password after change

*This CVE identifier was assigned before realizing that this was not a bug in Foreman, but a feature of Active Directory.  It will remain assigned for future reference only.  See [the Active Directory password changes](/manuals/latest/index.html#4.1.1LDAPAuthentication) section of the manual or [Microsoft KB906305](https://support.microsoft.com/en-us/kb/906305) for more details.*

When using an Active Directory instance to log into Foreman (via an LDAP authentication source), it is possible to log into Foreman for up to one hour after a password change in AD using the old password.

* Fix to Foreman not required, reconfigure Active Directory
* Redmine issue [#11471](https://projects.theforeman.org/issues/11471)

#### <a id="2015-5233"></a>CVE-2015-5233: reports show/destroy not restricted by host authorization

Users with view_reports or destroy_reports permissions allows a user to view or delete reports from any host without taking their view_hosts permission into account.

The reports list and other views combine the reports and hosts permissions to only show reports for hosts that a user can view, but the individual report show/delete pages and APIs do not apply the hosts permissions.

*Mitigation:* remove view_reports and destroy_reports permissions from users until a fix is available, or add a search query to the role filter to restrict it.

* Affects Foreman 1.5.0 and higher
* Fix released in Foreman 1.9.1 and 1.8.4
* Redmine issue [#11579](https://projects.theforeman.org/issues/11579)

#### <a id="2015-5152"></a>CVE-2015-5152: require_ssl does not enforce HTTPS on API

The "require_ssl" setting in /etc/foreman/settings.yml should enforce that web requests sent to Foreman over HTTP are redirected to HTTPS, but this was found not to happen with API requests (e.g. from Hammer CLI). Foreman will process API requests over HTTP, but should have redirected.

Redirection won't help with credentials having already been sent, but should give some notification that the user/app is using the wrong URL.

*Mitigation:* add the following to the Apache HTTP VirtualHost, e.g. in `/etc/httpd/conf.d/05-foreman.d/api_request.conf`:

    RewriteEngine On
    RewriteRule ^/api/(.*) https://%{SERVER_NAME}/api/$1 [R,L]

* Affects Foreman 1.1 and higher
* Fix released in Foreman 1.9.0-RC1
* Redmine issue [#11119](https://projects.theforeman.org/issues/11119)

#### <a id="2015-3235"></a>CVE-2015-3235: edit_users permission allows changing of admin passwords

A user with the edit_users permission (e.g. with the Manager role) is allowed to edit admin users. This allows them to change the password of the admin user's account and gain access to it.

*Mitigation:* change roles of users with the edit_users permission, remove the *Unlimited* flag and set a search query of `admin = false`.

* Affects all known Foreman versions
* Fix released in Foreman 1.9.0-RC1
* Redmine issue [#10829](https://projects.theforeman.org/issues/10829)

#### <a id="2015-3199"></a>CVE-2015-3199: Discovery: auto provision rule not enforcing org/locations

*This CVE identifier was assigned before realizing that no released versions of Foreman Discovery were affected.  It will remain assigned for future reference only.*

The Foreman Discovery plugin auto provisioning rules do not enforce that the rule and the assigned host group are in the same organization and location.  This can allow a rule to be configured with mismatched orgs/locations, and for another user who has access to the rule but not the host group, to run it and provision a host into a group in a different org/location to their own.

* Affects no released versions of Foreman Discovery
* Fix released in Foreman Discovery 4.0.0
* Redmine issue [#10469](https://projects.theforeman.org/issues/10469)

#### <a id="2015-3155"></a>CVE-2015-3155: session cookie set without secure flag on HTTPS

The session cookie created when accessing the Foreman web UI over HTTPS is not set with the 'secure' flag, which may lead to session hijacking.

If a user successfully logs into Foreman, then accesses Foreman over HTTP (which redirects to HTTPS, but with a window of opportunity), the session ID will be sent unencrypted and the session may be hijacked by an attacker.

* Affects all known Foreman versions
* Fix released in Foreman 1.8.1
* Redmine issue [#10275](https://projects.theforeman.org/issues/10275)

#### <a id="2015-1844"></a>CVE-2015-1844: users are not restricted to organizations/locations

When a non-admin user is associated to organizations or locations, their access is not correctly restricted.  API access allows access to resources in any org/location, and UI access when the user is associated to more than one org/location is not restricted.

This allows users to read, edit and perform actions on resources (e.g. hosts) outside of the organizations or locations they have been assigned to.

* Affects Foreman 1.2.0 (TBC) and higher
* Fix released in Foreman 1.8.0-RC3 and 1.7.5
* Redmine issue [#9947](https://projects.theforeman.org/issues/9947)

#### <a id="2015-1816"></a>CVE-2015-1816: SSL certificate not verified on LDAP connections

When making an SSL connection to an LDAP authentication source in Foreman, the remote server certificate is accepted without any verification against known certificate authorities.

This can allow the LDAP connection between Foreman and the LDAP server to be attacked, and a different LDAP server could be contacted to authenticate users to Foreman.

* Affects Foreman 1.3.0 and higher
* Fix released in Foreman 1.7.4 and 1.8.0-RC2
* Redmine issue [#9858](https://projects.theforeman.org/issues/9858)

#### <a id="2014-3691"></a>CVE-2014-3691: SSL certificate verification bypass in smart proxy

The smart proxy (foreman-proxy) fails to block connections when no client SSL certificate is supplied, instead permitting any request.  Typically the smart proxy is configured to receive HTTPS requests with a client SSL certificate that is signed by the same CA (certificate authority) as its own, preventing unauthorized access to manage services such as DHCP, DNS and the Puppet CA.

It is strongly recommended to mitigate the problem by restricting access to the smart proxy.  More information on [foreman-announce](https://groups.google.com/forum/#!topic/foreman-announce/jXC5ixybjqo).

Thanks to Michael Moll, Jon McKenzie and Michael Messmore for reporting the issue.

* Affects all known Foreman versions
* Fix released in Foreman 1.6.2 and 1.5.4
* Redmine issue [#7822](https://projects.theforeman.org/issues/7822)
* Red Hat Bugzilla [#1150879](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-3691)

#### <a id="2014-3653"></a>CVE-2014-3653: stored cross site scripting (XSS) in template previews

Provisioning templates can store HTML and then evaluate HTML or JS content when using the editor's preview function.

Thanks to Aaron Stone for reporting this issue.

* Affects all known Foreman versions
* Fix released in Foreman 1.6.1
* Redmine issue [#7483](https://projects.theforeman.org/issues/7483)
* Red Hat Bugzilla [#1145398](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-3653)

#### <a id="2014-3590"></a>CVE-2014-3590: user logout vulnerable to CSRF

The user logout function could be triggered through cross-site request forgery (e.g. a redirect), causing a user to be logged out and lose their active session.

Thanks to Jan Hutař of Red Hat for discovering this issue.

* Affects all known Foreman versions
* Fix released in Foreman 1.6.1
* Redmine issue [#6999](https://projects.theforeman.org/issues/6999)
* Red Hat Bugzilla [#1128108](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-3590)

#### <a id="2014-3531"></a>CVE-2014-3531: stored cross site scripting (XSS) in operating system names

Operating system names and descriptions could store and cause evaluation of HTML in page views, allowing a cross site scripting (XSS) attack against the user.

Thanks to Jan Hutař of Red Hat for discovering this issue.

* Affects all known Foreman versions
* Fix released in Foreman 1.5.2
* Redmine issue [#6580](https://projects.theforeman.org/issues/6580)
* Red Hat Bugzilla [#1108745](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-3531)

#### <a id="2014-3492"></a>CVE-2014-3492: stored cross site scripting (XSS) in YAML preview

The host YAML page, used to preview the Foreman response for the Puppet ENC, will evaluate HTML stored in any host data such as parameters or comments, allowing a cross site scripting (XSS) attack against the user.

* Affects all known Foreman versions
* Fix released in Foreman 1.4.5 and 1.5.1
* Redmine issue [#6149](https://projects.theforeman.org/issues/6149)
* Red Hat Bugzilla [#1108241](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-3492)

#### <a id="2014-3491"></a>CVE-2014-3491: stored cross site scripting (XSS) in notification dialogs

When resources (e.g. a host group) were saved or deleted through the web UI, the name of the resource would be evaluated unsafely inside the notification popup, allowing a cross site scripting (XSS) attack against the user changing the resource.

Thanks to Adam Salah of the Red Hat Satellite 6 QE Team for discovering this issue.

* Affects all known Foreman versions
* Fix released in Foreman 1.4.5 and 1.5.1
* Redmine issue [#5881](https://projects.theforeman.org/issues/5881)
* Red Hat Bugzilla [#1100313](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-3491)

#### <a id="2014-0007"></a>CVE-2014-0007: TFTP boot file fetch API permits remote code execution

The Smart Proxy API for downloading boot files from installation media to the TFTP server was vulnerable to remote code execution exploits.

Thanks to Lukas Zapletal of the Red Hat Foreman Team for discovering this issue.

* Affects all known Foreman versions
* Fix released in Foreman 1.4.5 and 1.5.1
* Redmine issue [#6086](https://projects.theforeman.org/issues/6086)
* Red Hat Bugzilla [#1105369](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-0007)

#### <a id="2014-0208"></a>CVE-2014-0208: stored cross site scripting (XSS) in search auto-completion

The search auto-completion was vulnerable to a stored cross site scripting (XSS) attack via completion of (global/host) parameters in search keys.

Thanks to Jan Hutař of Red Hat for discovering this issue.

* Affects all known Foreman versions
* Fix released in Foreman 1.4.4 and 1.5.0
* Redmine issue [#5471](https://projects.theforeman.org/issues/5471)
* Red Hat Bugzilla [#1094642](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-0208)

#### <a id="2014-0192"></a>CVE-2014-0192: provisioning template previews are world-readable

Provisioning templates previews ("spoof") are accessible without authentication when used with the hostname parameter.

* Affects Foreman 1.4.0 to 1.4.3 inclusive
* Fix released in Foreman 1.4.4 and 1.5.0
* Redmine issue [#5436](https://projects.theforeman.org/issues/5436)
* Red Hat Bugzilla [#1092354](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-0192)

#### <a id="2014-0135"></a>CVE-2014-0135: Kafo leaves world-readable default_values.yaml file

When Kafo (used in the Foreman installer) runs, a /tmp/default_values.yaml file is written to and created with world readable permissions.  This is prone to race-condition attacks and contains default values for all parameters, such as autogenerated passwords.

* Affects all known Kafo versions
* Fix released in Kafo 0.3.17 and 0.5.2 (to Foreman 1.4 and 1.5 repos respectively)
* Redmine issue [#4648](https://projects.theforeman.org/issues/4648)
* Red Hat Bugzilla [#1076335](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-0135)

#### <a id="2014-0090"></a>CVE-2014-0090: session fixation, new session IDs are not generated on login

Upon successful login, a new session ID was not generated for the user, so an attacker who had set the session ID in the request from the user's browser would be able to exploit the escalated session with the user's privileges.

Thanks to Jeremy Choi and Keqin Hong of the Red Hat HSS Pen-Test Team for discovering this issue.

* Affects all known Foreman versions
* Fix released in Foreman 1.4.2
* Redmine issue [#4457](https://projects.theforeman.org/issues/4457)
* Red Hat Bugzilla [#1072151](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-0090)

#### <a id="2014-0089"></a>CVE-2014-0089: stored cross site scripting (XSS) on 500 error page

The 500 error page was vulnerable to stored cross site scripting attacks, where the error message was rendered without HTML encoding.  In addition, bookmarks could be saved by any user with HTML in the name which caused an error when rendering the bookmark list, leading to a 500 error and execution of the HTML in the browser.

Thanks to Jeremy Choi and Keqin Hong of the Red Hat HSS Pen-Test Team for discovering this issue.

* Affects Foreman 1.4.0 to 1.4.1 inclusive
* Fix released in Foreman 1.4.2
* Redmine issue [#4456](https://projects.theforeman.org/issues/4456)
* Red Hat Bugzilla [#1071741](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2014-0089)

#### <a id="2013-4386"></a>CVE-2013-4386: SQL injection in host/host group parameter overrides

Host and host group parameter overrides (lookup_values) allowed SQL injection from the host FQDN or host group label.

* Fix released in Foreman 1.2.3
* Redmine issue [#3160](https://projects.theforeman.org/issues/3160)
* Red Hat Bugzilla [#1013076](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2013-4386)

#### <a id="2013-4182"></a>CVE-2013-4182: hosts API privilege escalation

The /api/hosts API was found to provide access to all hosts without checking whether the current user has privileges to view a particular host.

Thanks to Daniel Lobato Garcia of CERN IT-PES-PS for discovering this issue.

* Fix released in Foreman 1.2.2
* Redmine issue [#2863](https://projects.theforeman.org/issues/2863)
* Red Hat Bugzilla [#990374](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2013-4182)

#### <a id="2013-4180"></a>CVE-2013-4180: DoS via hosts controller input conversion

Power and IPMI boot actions converted user input to symbols, which could lead to memory exhaustion.

Thanks to Marek Hulan of the Red Hat Foreman Team for discovering this issue.

* Fix released in Foreman 1.2.2
* Redmine issue [#2860](https://projects.theforeman.org/issues/2860)
* Red Hat Bugzilla [#989755](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2013-4180)

#### <a id="2013-2121"></a>CVE-2013-2121: bookmarks remote code execution

Bookmarks could be created in Foreman containing data that was later executed arbitrarily when reading the bookmark.

Thanks to Ramon de C Valle of the Red Hat Product Security Team for discovering this issue.

* Fix released in Foreman 1.2.0
* Redmine issue [#2631](https://projects.theforeman.org/issues/2631)
* Red Hat Bugzilla [#968166](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2013-2121)

#### <a id="2013-2113"></a>CVE-2013-2113: admin user creation, privilege escalation

Non-admin user with permissions to create or edit other users were able to change the admin flag, or assign roles that they themselves do not have, enabling a privilege escalation.

Thanks to Ramon de C Valle of the Red Hat Product Security Team for discovering this issue.

* Fix released in Foreman 1.2.0
* Redmine issue [#2630](https://projects.theforeman.org/issues/2630)
* Red Hat Bugzilla [#966804](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2013-2113)

#### <a id="2013-0210"></a>CVE-2013-0210: Arbitrary command execution risk in smart proxy

Requests to the smart proxy Puppet run API were not properly escaped when running the Puppet command, leading to possible arbitrary command execution.

* Fix released in Foreman 1.2.0

#### <a id="2013-0187"></a>CVE-2013-0187: XMLHttpRequest bypasses authorization

XMLHttpRequest or AJAX requests to Foreman were not subject to authorization checks, enabling privilege escalation for authenticated users.

* Fix released in Foreman 1.1

#### <a id="2013-0174"></a>CVE-2013-0174: exposed hashed root passwords can be retrieved by unauthenticated remote users

The external node classifier (ENC) API in Foreman was accessible to any remote host and the output would contain the hashed root psasword (used for unattended installation).  Authentication and authorization features were added to the ENC API to secure this data.

Thanks to Andreas Rogge for discovering this issue.

* Fix released in Foreman 1.1
* Redmine issue [#2069](https://projects.theforeman.org/issues/2069)

#### <a id="2013-0173"></a>CVE-2013-0173: insecure fixed salt "foreman" for passwords

The salt used to hash root passwords (used for unattended installation) was fixed to the string "foreman" instead of being randomized.

* Fix released in Foreman 1.1
* Redmine issue [#2069](https://projects.theforeman.org/issues/2069)

#### <a id="2013-0171"></a>CVE-2013-0171: import allows unauthenticated YAML uploads/parsing leading to arbitrary code execution

Fact and report import APIs in Foreman were accessible to any remote host and accepted YAML input, allowing arbitrary objects to be created on the Foreman server via YAML.  Authentication and authorization features were added to the import APIs to prevent this.

* Fix released in Foreman 1.1
* Redmine issue [#2121](https://projects.theforeman.org/issues/2121)

#### <a id="2012-5648"></a>CVE-2012-5648: SQL injection through search mechanism

Input to the search mechanism in Foreman was not escaped when constructing queries, enabling SQL injection into the resulting query.

* Fix released in Foreman 1.0.2

#### <a id="2012-5477"></a>CVE-2012-5477: world writable files in smart proxy

The smart proxy daemon ran with a umask of 0, causing files and directories written by it to have world-writable bits set.  Files managed by the smart proxy could be modified by local users on the same host.

* Fix released in Foreman 1.1
* Redmine issue [#1929](https://projects.theforeman.org/issues/1929)

## GPG keys

The Foreman project uses multiple GPG keys to sign packages and release artifacts.  All stable releases will be signed by one of the keys.  Nightly and plugin Debian packages will be signed, while nightly and plugin RPM packages will not (this may change in the future).

Signing for the Debian family of operating systems is via secure apt and more information, including verification steps can be found [on the Debian web site](https://wiki.debian.org/SecureApt#Debian_archive_key_expiry).  RPMs themselves are signed and can be verified using `rpm --checksig PACKAGE`.  All yum repository configs set up by foreman-release RPMs or the installer will enable GPG checking by default.

Key management is changing at the time of writing to cycle nightly keys every two years, and issue limited duration keys per stable release.

<div>
  <table class="table table-bordered table-condensed">
    <thead>
      <tr>
        <th>Key ID</th>
        <th>Fingerprint</th>
        <th>Description</th>
        <th>Created</th>
        <th>Expires</th>
        <th>Revoked</th>
        <th>Notes</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0x1DCB15D12CA140EEF4947E5766CF053FE775FF07">E775FF07</a></td>
        <td>1DCB 15D1 2CA1 40EE F494  7E57 66CF 053F E775 FF07</td>
        <td>Foreman Archive Signing Key</td>
        <td style='white-space:nowrap'>2010-11-10</td>
        <td style='white-space:nowrap'></td>
        <td style='white-space:nowrap'><a href="https://groups.google.com/forum/#!topic/foreman-announce/BiIT784Mb7Q">2014-07-08</a></td>
        <td>Used up to Foreman 1.5.1</td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0x7059542D5AEA367F78732D02B3484CB71AA043B8">1AA043B8</a></td>
        <td>7059 542D 5AEA 367F 7873  2D02 B348 4CB7 1AA0 43B8</td>
        <td>Foreman Automatic Signing Key (2014)</td>
        <td style='white-space:nowrap'>2014-07-01</td>
        <td style='white-space:nowrap'>2016-06-30</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0xAE0AF310E2EA96B6B6F4BD726F8600B9563278F6">563278F6</a></td>
        <td>AE0A F310 E2EA 96B6 B6F4  BD72 6F86 00B9 5632 78F6</td>
        <td>Foreman Automatic Signing Key (2016)</td>
        <td style='white-space:nowrap'>2016-04-08</td>
        <td style='white-space:nowrap'>2018-04-08</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0xA91E2984667D1F07">667D1F07</a></td>
        <td>503E FA96 89AA AD57 D693  6514 A91E 2984 667D 1F07</td>
        <td>Foreman Release Signing Key (1.6)</td>
        <td style='white-space:nowrap'>2014-08-14</td>
        <td style='white-space:nowrap'>2015-08-14</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0x4C258BD42D762E88">2D762E88</a></td>
        <td>730A 9338 F93E E729 2EAC  2052 4C25 8BD4 2D76 2E88</td>
        <td>Foreman Release Signing Key (1.7)</td>
        <td style='white-space:nowrap'>2014-11-10</td>
        <td style='white-space:nowrap'>2016-11-09</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0x28F5A69D225C9B71">225C9B71</a></td>
        <td>64E3 7B1F A6C0 2416 6B53  5495 28F5 A69D 225C 9B71</td>
        <td>Foreman Release Signing Key (1.8)</td>
        <td style='white-space:nowrap'>2015-03-09</td>
        <td style='white-space:nowrap'>2016-03-08</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0xE05F71576E2A21BF">6E2A21BF</a></td>
        <td>BEA5 E3F6 AF59 7107 0241  4514 E05F 7157 6E2A 21BF</td>
        <td>Foreman Release Signing Key (1.9)</td>
        <td style='white-space:nowrap'>2015-06-26</td>
        <td style='white-space:nowrap'>2016-06-25</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0xC1B2621DBE67E9DA">BE67E9DA</a></td>
        <td>9EFD 673A 649D 77F5 C615  44AC C1B2 621D BE67 E9DA</td>
        <td>Foreman Release Signing Key (1.10)</td>
        <td style='white-space:nowrap'>2015-10-07</td>
        <td style='white-space:nowrap'>2016-10-06</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0x335F3A453494A06D">3494A06D</a></td>
        <td>6681 20FA 0528 3FD2 AF60  FC3A 335F 3A45 3494 A06D</td>
        <td>Foreman Release Signing Key (1.11)</td>
        <td style='white-space:nowrap'>2016-02-17</td>
        <td style='white-space:nowrap'>2017-02-16</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0xB507F6A67D492D06">7D492D06</a></td>
        <td>860D D70A 378A 84CE 8D47  C10E B507 F6A6 7D49 2D06</td>
        <td>Foreman Release Signing Key (1.12)</td>
        <td style='white-space:nowrap'>2016-05-31</td>
        <td style='white-space:nowrap'>2017-05-31</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="https://pgp.mit.edu:11371/pks/lookup?op=get&search=0x4EA2F7E77DFE6FC2">7DFE6FC2</a></td>
        <td>84E7 90DF FB1D 2EAE C429  C6CD 4EA2 F7E7 7DFE 6FC2</td>
        <td>Foreman Release Signing Key (1.13)</td>
        <td style='white-space:nowrap'>2016-09-05</td>
        <td style='white-space:nowrap'>2017-09-05</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/F06D8950.pub">F06D8950</a></td>
        <td>AF74 2A91 BF76 6333 E9FF  5EAA BFE5 1511 F06D 8950</td>
        <td>Foreman Release Signing Key (1.14)</td>
        <td style='white-space:nowrap'>2016-12-06</td>
        <td style='white-space:nowrap'>2017-12-06</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/9A8DAAD5.pub">9A8DAAD5</a></td>
        <td>6610 7FC8 658F F702 E849  9AC4 17A3 FD24 9A8D AAD5</td>
        <td>Foreman Release Signing Key (1.15)</td>
        <td style='white-space:nowrap'>2017-03-29</td>
        <td style='white-space:nowrap'>2018-03-29</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/897740E9.pub">5245FE1D</a></td>
        <td>41EE 8815 A84C ACA4 A583  5055 9C21 BCB2 8977 40E9</td>
        <td>Foreman Release Signing Key (1.16)</td>
        <td style='white-space:nowrap'>2017-09-21</td>
        <td style='white-space:nowrap'>2018-09-21</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/2A8CA27B.pub">2A8CA27B</a></td>
        <td>B59D DB6C AB83 5E19 14DE  4725 F5F9 54D9 2A8C A27B</td>
        <td>Foreman Release Signing Key (1.17)</td>
        <td style='white-space:nowrap'>2017-11-21</td>
        <td style='white-space:nowrap'>2018-11-21</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/57CEF41F.pub">57CEF41F</a></td>
        <td>6973 3EEC D1AE 1E23 71FA  04EA 4C3D D0B3 57CE F41F</td>
        <td>Foreman Release Signing Key (1.18)</td>
        <td style='white-space:nowrap'>2018-04-10</td>
        <td style='white-space:nowrap'>2019-04-10</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/46020A10694FA479.pub">46020A10694FA479</a></td>
        <td>CE31 59AA C3EC 09E5 1614  7754 4602 0A10 694F A479</td>
        <td>Foreman Release Signing Key (1.19)</td>
        <td style='white-space:nowrap'>2018-07-17</td>
        <td style='white-space:nowrap'>2019-07-17</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/5C75B050DD0692EB042B5C822EC99767565EA533.pub">2EC99767565EA533</a></td>
        <td>5C75 B050 DD06 92EB 042B  5C82 2EC9 9767 565E A533</td>
        <td>Foreman Release Signing Key (1.20)</td>
        <td style='white-space:nowrap'>2018-10-15</td>
        <td style='white-space:nowrap'>2019-10-15</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/BCF45390249051C42432F7EF107BC89F19D72D85.pub">107BC89F19D72D85</a></td>
        <td>BCF4 5390 2490 51C4 2432  F7EF 107B C89F 19D7 2D85</td>
        <td>Foreman Release Signing Key (1.21)</td>
        <td style='white-space:nowrap'>2019-01-11</td>
        <td style='white-space:nowrap'>2020-01-11</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/9365257981403859B36B3738163F76F3B36987A9.pub">9365257981403859B36B3738163F76F3B36987A9</a></td>
        <td>9365 2579 8140 3859 B36B  3738 163F 76F3 B369 87A9</td>
        <td>Foreman Release Signing Key (1.22)</td>
        <td style='white-space:nowrap'>2019-04-23</td>
        <td style='white-space:nowrap'>2020-04-22</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/4674C97BD8C2A3EF63BCB20788BB5C467B5B366A.pub">4674C97BD8C2A3EF63BCB20788BB5C467B5B366A</a></td>
        <td>4674 C97B D8C2 A3EF 63BC  B207 88BB 5C46 7B5B 366A</td>
        <td>Foreman Release Signing Key (1.23)</td>
        <td style='white-space:nowrap'>2019-07-29</td>
        <td style='white-space:nowrap'>2020-07-28</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/D885D3D9B12FA857CDECE3F1B76498E45AA9BCAD.pub">D885D3D9B12FA857CDECE3F1B76498E45AA9BCAD</a></td>
        <td>D885 D3D9 B12F A857 CDEC  E3F1 B764 98E4 5AA9 BCAD</td>
        <td>Foreman Release Signing Key (1.24)</td>
        <td style='white-space:nowrap'>2019-10-29</td>
        <td style='white-space:nowrap'>2020-10-28</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/06ABEFE26C1997E0C9E56508926EA0100579BAEE.pub">06ABEFE26C1997E0C9E56508926EA0100579BAEE</a></td>
        <td>06AB EFE2 6C19 97E0 C9E5  6508 926E A010 0579 BAEE</td>
        <td>Foreman Release Signing Key (2.0)</td>
        <td style='white-space:nowrap'>2020-02-11</td>
        <td style='white-space:nowrap'>2021-02-10</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/0F71D9EAC889A0F2C2CD8190628005A4B6F08CCF.pub">0F71D9EAC889A0F2C2CD8190628005A4B6F08CCF</a></td>
        <td>0F71 D9EA C889 A0F2 C2CD  8190 6280 05A4 B6F0 8CCF</td>
        <td>Foreman Release Signing Key (2.1)</td>
        <td style='white-space:nowrap'>2020-05-12</td>
        <td style='white-space:nowrap'>2021-05-12</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/939E2FD66DF9A4104869FD182A63B068C7C509FA.pub">939E2FD66DF9A4104869FD182A63B068C7C509FA</a></td>
        <td>939E 2FD6 6DF9 A410 4869  FD18 2A63 B068 C7C5 09FA</td>
        <td>Foreman Release Signing Key (2.2)</td>
        <td style='white-space:nowrap'>2020-08-03</td>
        <td style='white-space:nowrap'>2021-08-03</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/1CC363863DD64AF30638DB79C101586BE0745924.pub">1CC363863DD64AF30638DB79C101586BE0745924</a></td>
        <td>1CC3 6386 3DD6 4AF3 0638  DB79 C101 586B E074 5924</td>
        <td>Foreman Automatic Signing Key (2.3)</td>
        <td style='white-space:nowrap'>2020-11-02</td>
        <td style='white-space:nowrap'>2021-11-02</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/643253F71B82B1BEAF2E1D4FA439BD55AC2AD9F1.pub">643253F71B82B1BEAF2E1D4FA439BD55AC2AD9F1</a></td>
        <td>6432 53F7 1B82 B1BE AF2E  1D4F A439 BD55 AC2A D9F1</td>
        <td>Foreman Automatic Signing Key (2.4)</td>
        <td style='white-space:nowrap'>2021-02-01</td>
        <td style='white-space:nowrap'>2022-02-01</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/7EF7E6EA4022F241BB89A149955C283E7522CC3F.pub">7EF7E6EA4022F241BB89A149955C283E7522CC3F</a></td>
        <td>7EF7 E6EA 4022 F241 BB89  A149 955C 283E 7522 CC3F</td>
        <td>Foreman Automatic Signing Key (2.5)</td>
        <td style='white-space:nowrap'>2021-04-26</td>
        <td style='white-space:nowrap'>2022-04-26</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/C8B9E30B0DBCAB595E98DF5C965467189B776908.pub">C8B9E30B0DBCAB595E98DF5C965467189B776908</a></td>
        <td>C8B9 E30B 0DBC AB59 5E98  DF5C 9654 6718 9B77 6908</td>
        <td>Foreman Automatic Signing Key (3.0)</td>
        <td style='white-space:nowrap'>2021-08-02</td>
        <td style='white-space:nowrap'>2022-08-02</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/5B7C3E5A735BCB4D615829DC0BDDA991FD7AAC8A.pub">5B7C3E5A735BCB4D615829DC0BDDA991FD7AAC8A</a></td>
        <td>5B7C 3E5A 735B CB4D 6158  29DC 0BDD A991 FD7A AC8A</td>
        <td>Foreman Automatic Signing Key (2021)</td>
        <td style='white-space:nowrap'>2021-07-23</td>
        <td style='white-space:nowrap'>2023-07-23</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/1CD4BC6A65EB598E53C66E176A3BF4ED1434F5D3.pub">1CD4BC6A65EB598E53C66E176A3BF4ED1434F5D3</a></td>
        <td>1CD4 BC6A 65EB 598E 53C6  6E17 6A3B F4ED 1434 F5D3</td>
        <td>Foreman Automatic Signing Key (3.1)</td>
        <td style='white-space:nowrap'>2021-11-09</td>
        <td style='white-space:nowrap'>2022-11-09</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/77F7076DFD4F373EF0F0E9AC8D746ED06DA7EB32.pub">77F7076DFD4F373EF0F0E9AC8D746ED06DA7EB32</a></td>
        <td>77F7 076D FD4F 373E F0F0  E9AC 8D74 6ED0 6DA7 EB32</td>
        <td>Foreman Automatic Signing Key (3.2)</td>
        <td style='white-space:nowrap'>2022-02-07</td>
        <td style='white-space:nowrap'>2023-02-07</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
       <tr>
        <td><a href="{{ site.baseurl }}/static/keys/5E77807805888E7F2F31A50E8321CBCA2A6A4BAA.pub">5E77807805888E7F2F31A50E8321CBCA2A6A4BAA</a></td>
        <td>5E77 8078 0588 8E7F 2F31  A50E 8321 CBCA 2A6A 4BAA</td>
        <td>Foreman Automatic Signing Key (3.3)</td>
        <td style='white-space:nowrap'>2022-05-03</td>
        <td style='white-space:nowrap'>2023-05-03</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/2A6F745AA62DE481567D3AF639D12077F120E13E.pub">2A6F745AA62DE481567D3AF639D12077F120E13E</a></td>
        <td>2A6F 745A A62D E481 567D 3AF6 39D1 2077 F120 E13E</td>
        <td>Foreman Automatic Signing Key (3.4)</td>
        <td style='white-space:nowrap'>2022-08-05</td>
        <td style='white-space:nowrap'>2023-08-05</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/51B9D1D1BADA3F001C8774046F7F9C618F5CA95B.pub">51B9D1D1BADA3F001C8774046F7F9C618F5CA95B</a></td>
        <td>51B9 D1D1 BADA 3F00 1C87  7404 6F7F 9C61 8F5C A95B</td>
        <td>Foreman Automatic Signing Key (3.5)</td>
        <td style='white-space:nowrap'>2022-11-07</td>
        <td style='white-space:nowrap'>2023-11-07</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/A21D56E01064415EDC8FC7597803ABC5FED77E93.pub">A21D56E01064415EDC8FC7597803ABC5FED77E93</a></td>
        <td>A21D 56E0 1064 415E DC8F  C759 7803 ABC5 FED7 7E93</td>
        <td>Foreman Automatic Signing Key (3.6)</td>
        <td style='white-space:nowrap'>2023-02-21</td>
        <td style='white-space:nowrap'>2024-02-21</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/DC71C75A8B5438E972C645078FCB3EC0BDCC85AE.pub">DC71C75A8B5438E972C645078FCB3EC0BDCC85AE</a></td>
        <td>DC71 C75A 8B54 38E9 72C6  4507 8FCB 3EC0 BDCC 85AE</td>
        <td>Foreman Automatic Signing Key (3.7)</td>
        <td style='white-space:nowrap'>2023-05-16</td>
        <td style='white-space:nowrap'>2024-05-15</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/79AAD6C6E922580DBC7BF46A0959620CCBE50FBE.pub">79AAD6C6E922580DBC7BF46A0959620CCBE50FBE</a></td>
        <td>79AA D6C6 E922 580D BC7B  F46A 0959 620C CBE5 0FBE</td>
        <td>Foreman Automatic Signing Key (3.8)</td>
        <td style='white-space:nowrap'>2023-08-22</td>
        <td style='white-space:nowrap'>2024-08-21</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/7EC13BEC88DA66692700BB9ACD9851C256641D7B.pub">7EC13BEC88DA66692700BB9ACD9851C256641D7B</a></td>
        <td>7EC1 3BEC 88DA 6669 2700  BB9A CD98 51C2 5664 1D7B</td>
        <td>Foreman Automatic Signing Key (3.9)</td>
        <td style='white-space:nowrap'>2023-11-14</td>
        <td style='white-space:nowrap'>2024-11-13</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/63B38BE51B2DDDAFF7EF7EC90A8F8D4093DD1D0C.pub">63B38BE51B2DDDAFF7EF7EC90A8F8D4093DD1D0C</a></td>
        <td>63B3 8BE5 1B2D DDAF F7EF  7EC9 0A8F 8D40 93DD 1D0C</td>
        <td>Foreman Automatic Signing Key (3.10)</td>
        <td style='white-space:nowrap'>2024-02-20</td>
        <td style='white-space:nowrap'>2025-02-19</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/CD41E7A87E353C3A26F891D24E7082461790A6E6.pub">CD41E7A87E353C3A26F891D24E7082461790A6E6</a></td>
        <td>CD41 E7A8 7E35 3C3A 26F8  91D2 4E70 8246 1790 A6E6</td>
        <td>Foreman Automatic Signing Key (3.11)</td>
        <td style='white-space:nowrap'>2024-05-20</td>
        <td style='white-space:nowrap'>2025-05-19</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/AEB8C6DDA2D3369B95E6AA414C6D3B24F1802F64.pub">AEB8C6DDA2D3369B95E6AA414C6D3B24F1802F64</a></td>
        <td>AEB8 C6DD A2D3 369B 95E6  AA41 4C6D 3B24 F180 2F64</td>
        <td>Foreman Automatic Signing Key (3.12)</td>
        <td style='white-space:nowrap'>2024-08-16</td>
        <td style='white-space:nowrap'>2025-08-16</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/1204513861C597FE74FA7009738B00A28CBDB523.pub">1204513861C597FE74FA7009738B00A28CBDB523</a></td>
        <td>1204 5138 61C5 97FE 74FA  7009 738B 00A2 8CBD B523</td>
        <td>Foreman Automatic Signing Key (3.13)</td>
        <td style='white-space:nowrap'>2024-11-05</td>
        <td style='white-space:nowrap'>2025-11-05</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/D4E77410AC533C0243BB0C03DDED2703FFA6EFE5.pub">D4E77410AC533C0243BB0C03DDED2703FFA6EFE5</a></td>
        <td>D4E7 7410 AC53 3C02 43BB  0C03 DDED 2703 FFA6 EFE5</td>
        <td>Foreman Automatic Signing Key (3.14)</td>
        <td style='white-space:nowrap'>2025-02-13</td>
        <td style='white-space:nowrap'>2026-02-13</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/E8C5B839A994276DB61B0228EF5D6BD3A8356411.pub">E8C5B839A994276DB61B0228EF5D6BD3A8356411</a></td>
        <td>E8C5 B839 A994 276D B61B  0228 EF5D 6BD3 A835 6411</td>
        <td>Foreman Automatic Signing Key (3.15)</td>
        <td style='white-space:nowrap'>2025-05-07</td>
        <td style='white-space:nowrap'>2026-05-07</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/4EF094BBD6C43ADA8E4190BD18357B59AD173208.pub">4EF094BBD6C43ADA8E4190BD18357B59AD173208</a></td>
        <td>4EF0 94BB D6C4 3ADA 8E41  90BD 1835 7B59 AD17 3208</td>
        <td>Foreman Automatic Signing Key (3.16)</td>
        <td style='white-space:nowrap'>2025-08-07</td>
        <td style='white-space:nowrap'>2026-08-07</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/2C219CE8AC0A3BA2EDE8B652509E3BD3D6AB9AD1.pub">2C219CE8AC0A3BA2EDE8B652509E3BD3D6AB9AD1</a></td>
        <td>2C21 9CE8 AC0A 3BA2 EDE8  B652 509E 3BD3 D6AB 9AD1</td>
        <td>Foreman Automatic Signing Key (3.17)</td>
        <td style='white-space:nowrap'>2025-11-10</td>
        <td style='white-space:nowrap'>2026-11-10</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/CAB7B75A67A3DE88F9F76C3728D5752EFF70B304.pub">CAB7B75A67A3DE88F9F76C3728D5752EFF70B304</a></td>
        <td>CAB7 B75A 67A3 DE88 F9F7  6C37 28D5 752E FF70 B304</td>
        <td>Foreman Automatic Signing Key (3.18)</td>
        <td style='white-space:nowrap'>2026-02-10</td>
        <td style='white-space:nowrap'>2027-02-10</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/9E0B13B8AF9E5CFCC1306EFE481C109CB4CA6B3F.pub">9E0B13B8AF9E5CFCC1306EFE481C109CB4CA6B3F</a></td>
        <td>9E0B 13B8 AF9E 5CFC C130  6EFE 481C 109C B4CA 6B3F</td>
        <td>Foreman Automatic Signing Key (3.19)</td>
        <td style='white-space:nowrap'>2026-04-29</td>
        <td style='white-space:nowrap'>2027-04-29</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/38F3FB92F2F0C352BC9B887935FDA52FFF7D88BF.pub">38F3FB92F2F0C352BC9B887935FDA52FFF7D88BF</a></td>
        <td>38F3 FB92 F2F0 C352 BC9B  8879 35FD A52F FF7D 88BF</td>
        <td>Foreman Automatic Signing Key (5.0)</td>
        <td style='white-space:nowrap'>2026-08-09</td>
        <td style='white-space:nowrap'>2027-08-09</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
      <tr>
        <td><a href="{{ site.baseurl }}/static/keys/2DCB79F98C988F312B9B24ACB46D7FF28E2FD79D.pub">2DCB79F98C988F312B9B24ACB46D7FF28E2FD79D</a></td>
        <td>2DCB 79F9 8C98 8F31 2B9B  24AC B46D 7FF2 8E2F D79D</td>
        <td>Foreman Automatic Signing Key (5.1)</td>
        <td style='white-space:nowrap'>2026-11-10</td>
        <td style='white-space:nowrap'>2027-11-10</td>
        <td style='white-space:nowrap'></td>
        <td></td>
      </tr>
    </tbody>
  </table>
</div>

### Key changes in July 2014

In July 2014 after a server was compromised, the existing GPG key (0xE775FF07) was revoked and replaced with a new key (0x1AA043B8) as a precaution.  All existing packages were re-signed with the new key and thereafter, new major releases are signed with new per-release keys.

All users with the old key trusted are urged to immediately disable this as follows:

* Debian users must run `sudo apt-key del E775FF07`
* RPM users must run `sudo rpm -e gpg-pubkey-e775ff07-4cda3cf9`

More information is available in [the announcement](https://groups.google.com/forum/#!topic/foreman-announce/BiIT784Mb7Q).
