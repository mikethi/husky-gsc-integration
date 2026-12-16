# Porting plan

## Phase 1: source audit

- Read repository AGENTS.md and subsystem contribution instructions.
- Pin target kernel commit and record all source hashes.
- Compare target GSA driver, header, Kconfig, Makefile and Husky DTS.
- Review Google reference GSA core, mailbox, GSC driver, UAPI and DTS.
- Resolve target kernel generation and board revision differences.

## Phase 2: design

- Specify GSA parent compatible and resources.
- Specify mailbox API, locking, timeout and DMA ownership.
- Specify child enumeration and GSC probe dependencies.
- Specify userspace ABI and error semantics.
- Document unresolved clock, power, interrupt, S2MPU and reserved-memory
  dependencies.

## Phase 3: implementation

- Use a separate kernel worktree based on the verified target upstream.
- Keep changes in small, reviewable patches.
- Preserve unrelated existing checkouts.
- Do not modify physical-device state.

## Phase 4: validation

- Compile-time ABI layout assertions.
- Mock mailbox tests.
- Request and reply bounds tests.
- Error, timeout, interruption and teardown tests.
- Device-tree schema and static consistency checks.
- Build validation where the required toolchain is available.

## Phase 5: review

- Audit every changed file and patch.
- Record hashes and exact commands.
- Distinguish tested, documented-only, partial and unverified claims.
