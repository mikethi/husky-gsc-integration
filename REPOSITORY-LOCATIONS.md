# Repository and Workspace Locations

Generated: 2026-12-16T04:02:39Z

This is the central location map for the Husky, GSC/GSA,
ConfigInfrastructure, and Omamobile work.

## Central publication repository

- Local location: `~/husky-gsc-integration`
- Git remote: `https://github.com/mikethi/husky-gsc-integration.git`
- Role: central documentation, reviewed research, provenance,
  test records, and sanitized execution reports.

## Known repositories and workspaces

| Workspace | Local location | Purpose |
|---|---|---|
| Central integration | `~/husky-gsc-integration` | Central documentation and publication |
| Omamobile upstream | `~/linux-omamobile` | Upstream reference; do not publish to upstream |
| Omamobile kernel fork | `~/mikethi-linux-omamobile` | User-owned kernel fork |
| Omamobile userspace work | `~/omamobile-gsc-github-work/repo` | Userspace integration work |
| Physical Husky Omamobile checkout | `~/husky-ufs-online-20261210T081133Z/sources/omamobile` | Physical-device Termux test checkout |
| Kernel Husky stage-one worktree | `~/linux-omamobile-husky-stage1-20261206T071039Z` | Existing kernel integration worktree |

The locations below are checked against this Termux environment.
A missing directory is reported as missing, not assumed to exist.

## Live Git inventory

### Central integration

- Location: `~/husky-gsc-integration`
- Git remote: `https://github.com/mikethi/husky-gsc-integration.git`
- Branch: `main`
- HEAD: `22a07102cd07afb6173a6af39565fe95ad44c89f`
- Working tree: has local changes

### Omamobile upstream

- Location: `~/linux-omamobile`
- Git remote: `https://github.com/derekross/linux-omamobile.git`
- Branch: `omamobile`
- HEAD: `04c3e2822ee62e6f1bc4b895aa694ca86c947b07`
- Working tree: clean

### Omamobile kernel fork

- Location: `~/mikethi-linux-omamobile`
- Git remote: `https://github.com/mikethi/linux-omamobile.git`
- Branch: `omamobile`
- HEAD: `d51b3a8692c303d2e0f60831050d0ae3fc6fecbe`
- Working tree: clean

### Omamobile userspace work

- Location: `~/omamobile-gsc-github-work/repo`
- Git remote: `https://github.com/mikethi/omamobile.git`
- Branch: `work/husky-gsc-integration-20261215`
- HEAD: `af1fce7d3fd938291ef3efd9987e09711f7b3048`
- Working tree: has local changes

### Physical Husky Omamobile checkout

- Location: `~/husky-ufs-online-20261210T081133Z/sources/omamobile`
- Git remote: `https://github.com/mikethi/omamobile.git`
- Branch: `test/omarchy-reboot-coordinator-policy-20261214T052108Z`
- HEAD: `af1fce7d3fd938291ef3efd9987e09711f7b3048`
- Working tree: has local changes

### Kernel Husky stage-one worktree

- Location: `~/linux-omamobile-husky-stage1-20261206T071039Z`
- Git remote: `https://github.com/derekross/linux-omamobile.git`
- Branch: `integration/husky-capabilities-20261206T071039Z`
- HEAD: `0207e6a3eda3df445fb9dd000f46fe82a2685297`
- Working tree: clean

## Other locations

- Captured script archive: `~/script-run-archive`
- Capture runner: `~/run-captured.sh`
- Publication review: `~/script-run-archive/publication-review.txt`
- Local documentation backups: `~/repository-map-backups`
- WSL AOSP and ConfigInfrastructure research paths belong to the
  separate WSL environment and are not assumed to be accessible
  from this Termux session.

## Publication policy

- This repository is the single central publication destination.
- Other repositories remain source and upstream workspaces.
- Execution logs remain private in the local archive by default.
- Only reviewed, sanitized records may be copied here.
- Never publish credentials, private keys, raw security material,
  sensitive device identifiers, or unrestricted firmware contents.
- No automatic commits, pushes, merges, resets, or rebases are done
  by this documentation script.

## Worktree inventory

~/linux-omamobile                               04c3e2822 [omamobile]
~/linux-omamobile-husky-stage1-20261206T071039Z 0207e6a3e [integration/husky-capabilities-20261206T071039Z]
