# OpenTest Labs · organization repository

This repository is the organization-level `.github` repository for the
[OpenTest-Labs](https://github.com/OpenTest-Labs) GitHub organization. It holds
the files GitHub renders for the organization itself. It is not a product,
library, or service repository.

## What GitHub renders from here

| Path | Where it appears |
| --- | --- |
| [`profile/README.md`](./profile/README.md) | The organization profile page: <https://github.com/OpenTest-Labs> |
| `README.md` (this file) | This repository's own landing page: <https://github.com/OpenTest-Labs/.github> |
| [`profile/assets/`](./profile/assets/) | Images referenced by the organization profile |
| [`assets/brand/`](./assets/brand/) | Public brand assets: icon masters, production size sets, and the device category line icons |

Only files under `profile/` are published on the organization page; every other
path is only read in this repository's context.

## Editing rules

- The organization profile is the single source of truth for the ecosystem
  introduction, repository responsibilities and boundaries, and the ecosystem
  map. Maintain it in `profile/README.md` and nowhere else — a second copy kept
  in another repository will drift out of date.
- Keep this root README about the repository itself. Ecosystem content belongs
  in `profile/README.md`, so that it is written and reviewed only once.
- Reference images with paths relative to `profile/`, for example
  `./assets/opentest-org-three-routes.png`. An image that lives outside
  `profile/` is referenced by its full raw URL so the organization page always
  renders it.
- The organization profile is public. Do not add product secrets, private
  hostnames, or unreleased customer information.
- Product source code, releases, and deployment assets never belong here; every
  project owns its own repository.

## Organization-level files

Community health files that apply to every repository in the organization
belong in this repository so that each repository inherits them.

| File | Status |
| --- | --- |
| [`LICENSE`](./LICENSE) | Published: MIT. Repositories that do not carry their own licence inherit this one. |
| [`SECURITY.md`](./SECURITY.md) | Published: the default security policy, the private vulnerability reporting channel, and a security contact address. |
| `CONTRIBUTING.md` | Not published yet. |
| `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md` | Not published yet. |

Each published file is organization-level: it is written to hold for every
repository that does not define its own, so it states no project-specific
scope, version, or internal practice.

## Brand

The OpenTest glyph is locked: do not alter its shapes, proportions, or the red
status dot. The public brand assets — icon masters, production size sets, and
device category icons — live in [`assets/brand/`](./assets/brand/) and are
released under the MIT licence, Copyright (c) 2026 Xin.Pu; that licence does not
grant the right to use the OpenTest or OpenTest Labs name, or the glyph as a
mark, or to imply endorsement. The organization's own [`LICENSE`](./LICENSE)
covers this repository's text.

## Ecosystem

For the repository map, responsibilities, boundaries, and governance, see the
[organization profile](./profile/README.md) or the rendered page at
<https://github.com/OpenTest-Labs>.
