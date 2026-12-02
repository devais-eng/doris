# EXTENSION_AGENTS.md — devais fork of Apache Doris

This repository is the devais fork of Apache Doris. Doris is planned to become a primary Lakehouse engine of the
devais Data Platform. The fork exists to carry the functionality the platform needs and Apache Doris does not have.

This file holds the rules of the fork. They add to `AGENTS.md`; where the two disagree about fork work, this file
wins. Detailed plans are not kept here: they live under `devais/planning/`.

## Two kinds of change

Every change is one of the following, and the kind decides the branch it is developed on.

- **Upstreamable.** A fix or function Apache Doris could accept. It is designed and isolated so that it can be
  sent upstream, and it contains no fork code.
- **Fork-only.** Everything else. It follows the additive rule below.

## Remotes and branches

| Name | What it is |
|---|---|
| `origin` | `devais-eng/doris`, the fork. |
| `upstream` | `apache/doris`. Fetch only; pushing to it is disabled. |
| `branch-4.2` | A mirror of `upstream/branch-4.2`, the Doris release line the fork is built on. Locked on the fork. |
| `master` | A mirror of `upstream/master`. Locked on the fork. |
| `devais/4.2` | The fork's default branch: `branch-4.2` plus the fork's work. Builds for the Data Platform come from here. |
| `devais/main` | `master` plus the fork's rules. Not built for the platform. Used to try fork work against `master` ahead of the next release line. |
| `devais/<type>/<topic>` | Fork-only work. Cut from `devais/4.2`, merged back by pull request. |
| `devais/up/<topic>` | Upstreamable work. Cut from `master`, sent to `apache/doris` as a pull request. |

- `<type>` is the Doris commit tag of the change: `feature`, `fix`, `improvement`, `opt`, `refactor`, `test`,
  `chore`, `deps` or `other`. The branch `devais/fix/...` therefore carries commits titled `[fix](...)`.
- A pull request for fork-only work targets `devais-eng/doris`, base `devais/4.2`. `gh pr create` on a fork
  defaults to the parent repository, so pass `--repo devais-eng/doris --base devais/4.2`. Never open a fork-only
  pull request against `apache/doris`.
- When the fork needs an upstreamable change before a Doris release carries it, its commits are cherry-picked
  from the `devais/up/*` branch onto `devais/4.2`. The branch itself is not merged, because it is based on `master`.

### Following upstream

- The mirrors are updated only from upstream: `gh repo sync devais-eng/doris -b branch-4.2` (or `-b master`), then
  fast-forward the local branch. A direct push to a mirror is rejected.
- `devais/4.2` follows upstream by merging `branch-4.2` into it. It is never rebased and never force-pushed.
- Doris release branches are not ancestors of `master`: backports are separate commits. `master` is therefore
  never merged into `devais/4.2`, and `branch-4.2` is never merged into `devais/main`.
- Moving to a later release line creates a new branch (`devais/4.3`, ...) from that line's mirror, and the fork's
  commits are replayed onto it. The additive rule exists to keep that replay small: new files move unchanged, and
  only the seams have to be found again.
- The rules in this file and the plans under `devais/planning/` are maintained on `devais/4.2`. The copies on
  `devais/main` can be out of date.

## The additive rule

Fork-only work adds new files. It does not edit existing Doris files.

- Doris builtins, operators and existing behavior are never changed. A stock Doris session behaves on a fork build
  exactly as it does on Apache Doris.
- Where new code has to be reached from Doris, the connection is one small edit in one place (a "seam"), and the
  logic stays in the fork's own files. For example, a list of new functions is kept in its own class and
  registered with one line, not added line by line to a Doris list.
- Every seam is listed in the table below. A change that needs a new seam adds its row in the same pull request.
  An edit to an existing Doris file that is not in the table is a violation of this rule.
- The fork does not add Thrift or Protobuf field ids, edit-log operation codes or any other persisted or wire
  format on its own. Upstream owns those numbers, and a fork-only value can collide with a later
  upstream one. No current work needs this. When a workstream first does, the choice of numbers is
  recorded under `devais/planning/` before that code is written.

### Seams

| Existing Doris file | Edit | Why |
|---|---|---|
| `AGENTS.md` | The section that points to this file | So that agents load these rules |

## Commits

- The commit title is `[<tag>](<scope>) <Summary>`, with the tags listed above and a lowercase scope that names
  the area changed (`nereids`, `fe`, `be`, `build`, ...). The summary is in the imperative mood.
- The commit body follows `.github/PULL_REQUEST_TEMPLATE.md`, filled in. Its testing section states only tests
  that were actually run.
- `AGENTS.md`, this file and `devais/planning/` are part of the fork and are committed on `devais/*` branches.
- Commit with your GitHub noreply address, set in this repository's local git config.
- Commits on a `devais/up/*` branch must be acceptable to Apache Doris as they are: no reference to devais, to
  this file or to fork-only code.

## Workstreams

Each entry states the goal and what is already decided. The design and the order of work are in
`devais/planning/`.

### Dremio compatibility over Flight SQL

Goal: existing Dremio clients keep working when they are pointed at Doris.

- A converter turns Dremio SQL into Doris SQL text. It parses with Dremio's Calcite fork.
- The converter does not know types. It writes every whitelisted scalar function, every cast that differs and
  every operator that differs as a call to a new function named `dremio_<name>(...)`. It never writes the native
  Doris form as a shortcut.
- Each `dremio_*` function is a new FE function class. It declares only the argument types Dremio accepts, and it
  matches them exactly, so that a call Dremio rejects fails instead of being cast to a builtin signature.
- After binding, the class replaces itself with a native Doris expression wherever one gives Dremio's value and
  type (`RewriteWhenAnalyze`). Only functions with no native equivalent get new BE code.
- The `dremio_*` names are a contract between the converter and the FE. Both sides must hold the same list.
- Dremio behavior is served by an FE, not by a gateway in front of Doris. Native Flight SQL must stay available.
- Metadata queries that Dremio clients send as SQL (`INFORMATION_SCHEMA.SCHEMATA`, `TABLES`, `COLUMNS`) are routed
  to the matching Doris commands.

### Logical views and logical catalogs

Goal: users create logical catalogs that hold databases and views, so that the platform's layered view
organization can be ported. Defining views inside external catalogs such as Iceberg stays the long-term direction.

- Persistence is not designed yet. Writing these objects to the FE journal is a new persisted format, so the
  additive rule requires a recorded decision before any code.

### Nessie catalog

Goal: read and write Iceberg tables through Nessie with the Nessie client, to avoid the problems of Nessie's
Iceberg REST endpoint (https://github.com/projectnessie/nessie/pull/10033).

- First step: one catalog bound to a single reference (`main`, or a branch set on the catalog).
- Doris currently rejects `iceberg.catalog.type = nessie` on purpose. Enabling it will need a seam.

### Authentication and authorization

Goal: platform users migrate without changing how they sign in or what they may access. Users and permissions are
kept outside Doris and hooked in.

- The work is tracked in its own repository.
- Doris already has plugin interfaces for this (`fe/fe-authentication`, `fe/fe-authorization`). Integration goes
  through them, so that no Doris code is edited.
