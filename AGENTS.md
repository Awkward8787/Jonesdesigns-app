# AGENTS.md

## Cursor Cloud specific instructions

### Current repository state (greenfield / docs-only)

As of this environment setup, the repository contains **only documentation** — there is no
application source code, package manifest, build system, test suite, or lint configuration yet:

- `README.md` — project title placeholder.
- `CursorPK.md` — governance/execution rules for this repo (read before doing any work).
- `docs/JONES_DESIGNS_STUDIO_PRD.md` — baseline PRD for the planned product.

Because of this, there is currently **nothing to install, build, lint, test, or run**. The update
script is intentionally a guarded no-op today (see below), and any "run the app end to end" step is
not applicable until application code is added.

### Product context (from the PRD)

`Jones Designs Studio` is planned as a **native iOS app** (client/project management, room
measurement, cut-list calculators, estimates/approvals, jobsite capture). Backend/system ownership
per the PRD:

- **Appwrite** — application data, auth, roles, project workflows.
- **Medusa v2** — physical commerce source of truth (Node.js/TypeScript).
- **StoreKit 2** — digital iOS purchases and entitlements.

Implication for cloud agents: the primary app is a **native iOS target that requires macOS + Xcode
and cannot be built or run on this Linux cloud VM**. If/when iOS code lands, build/run it on macOS.
Server-side pieces (a Medusa v2 backend, Appwrite config, or any web tooling) are Node.js-based and
*can* run here once they exist.

### Toolchain available on the VM

`node` (v22), `npm` (v10), `python3` (3.12), `pip`, and `git` are preinstalled. Swift/Xcode are not
available (Linux). No language runtime needs to be installed by the update script for the current
docs-only state.

### When code is added

The update script (configured via the Cursor environment) is guarded so it becomes active
automatically once dependency manifests appear:

- a `package.json` (e.g. a Medusa v2 backend or web tooling) → `npm ci` / `npm install`.
- a `requirements.txt` (Python tooling) → `pip install -r requirements.txt`.

If a different package manager/lockfile is introduced (`pnpm-lock.yaml`, `yarn.lock`,
`bun.lockb`, `Podfile`, etc.), update the environment's update script accordingly and document the
new build/test/run commands here.
