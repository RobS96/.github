# Security policy

This is the vulnerability disclosure policy for the public projects of
GitHub user [RobS96](https://github.com/RobS96) and for the domains
`apexsecurityint.com` and `frcshubert.com`. It follows coordinated
vulnerability disclosure as described in ISO/IEC 29147, and reports are
handled as described in ISO/IEC 30111. A project's own `SECURITY.md` adds
that project's scope and hardening details and takes precedence for it.

## Reporting a vulnerability

- **In a GitHub project:** use that repository's private vulnerability
  reporting (the **Security** tab, then **Report a vulnerability**). Never
  report in a public issue, pull request or discussion.
- **In one of the domains**, or if private reporting is unavailable:
  email the `Contact:` address in the domain's security.txt
  ([apexsecurityint.com](https://apexsecurityint.com/.well-known/security.txt),
  [frcshubert.com](https://frcshubert.com/.well-known/security.txt)),
  encrypted to the OpenPGP key that file lists.

Include what you found, how to reproduce it, the affected version or host,
and the impact you expect.

## What happens next

* **Acknowledgement** within 7 days.
* **Assessment** (severity using CVSS v4.0, affected versions or hosts)
  within 14 days.
* **Fix target**: 30 days for high and critical issues, 90 days otherwise,
  coordinated with you.
* **Disclosure**: for released software, a GitHub Security Advisory with a
  CVE identifier for any confirmed vulnerability; for a hosted service, a
  fix and a note to you once it is deployed. We credit you unless you
  prefer otherwise.

## Safe harbour

We will not take legal action against good-faith research that follows
this policy. Good faith means that you:

- access only what you need to demonstrate the issue, and never data or
  accounts that are not yours;
- do not degrade or disrupt any service: no denial-of-service, load or
  volumetric testing, and no automated scanning that generates significant
  traffic;
- do not use social engineering, phishing or physical attacks;
- stop and report as soon as you have confirmed a vulnerability, and give
  us reasonable time to fix it before any public disclosure.

## Out of scope

- Vulnerabilities in third-party platforms that these projects and domains
  use (GitHub, Cloudflare and others): report those to their vendor, and
  tell us if we are affected.
- Findings without a demonstrated security impact, such as missing
  best-practice headers on an error page, version banners or self-XSS.
- Output of automated tools without a verified, reproducible issue.
