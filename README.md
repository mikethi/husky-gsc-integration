# Husky GSC Integration

Public engineering workspace for researching and developing the
Google Zuma / Husky GSA and GSC integration for Omamobile.

## Scope

- Kernel GSA parent and GSC child integration.
- GSA mailbox API and lifecycle review.
- GSC character-device and ioctl ABI review.
- Husky-specific device-tree integration.
- Userspace interface, tests, and documentation.

## Safety boundary

This repository is for source-level engineering and mock validation.
It does not authorize physical device operations, firmware writes,
Trusty mailbox access, GSC reset commands, or hardware experiments.

## Project status

Research and design phase. Reference-kernel findings are not proof
that every register, interrupt, compatible, or power dependency is
valid for the target Omamobile kernel.

See `docs/` and `references/` before implementing changes.
