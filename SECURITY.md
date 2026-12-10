# Security Policy

This is the default security policy for repositories in the
[OpenTest-Labs](https://github.com/OpenTest-Labs) organization that do not
publish their own. A repository that carries its own `SECURITY.md` takes
precedence over this one.

## Reporting a vulnerability

Report privately. Do not open a public issue, and do not post details in a
discussion or pull request.

- Use **Report a vulnerability** on the repository's **Security** tab. This
  opens a private advisory that only the organization maintainers can read.
- If that option is not available on the affected repository, open the same
  form on any OpenTest-Labs repository that offers it, and name the affected
  repository in the report.
- The security contact address is **<pu.xin@outlook.com>** for anything that
  cannot go through the private form. Do not put credentials, tokens, or
  customer data in a first message.
- Include what you ran, the version or commit, the reproduction path, and the
  impact you observed.

## Scope

- The report should concern an OpenTest-Labs repository, a published package,
  or the content this organization publishes on GitHub.
- Third-party dependencies are not covered by this policy; report those to
  their own maintainers.
- Do not test against production systems, customer environments, or laboratory
  equipment you are not authorized to use. Do not include personal, customer,
  or laboratory data in a report.

## Supported versions

Support is decided per repository and is stated in that repository's own
policy, release notes, or package documentation. Where a repository publishes
prereleases only, fixes ship forward in the next prerelease.

## What happens with a report

Maintainers review the report privately, reproduce the issue, and coordinate
the fix and any advisory with the reporter. If a credential or token has been
exposed, rotate or revoke it first, then report it: a secret that reached a
repository or a build log is treated as compromised even when the repository is
private.

## Public disclosure

Please give the maintainers time to fix the issue before publishing details.
If a fix ships, the reporter is credited in the release notes or advisory when
they want to be.
