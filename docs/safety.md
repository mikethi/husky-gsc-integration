# Safety and scope constraints

This is source-level development and mock validation only.

Prohibited during this project unless separately and explicitly authorized:

- physical device reboot or reset;
- firmware writes or flashing;
- Trusty mailbox access;
- GSC hard reset commands;
- TPM/NOS calls against a physical device;
- raw register or memory access;
- changes to rollback floors, slots, or provisioning state.

Tests must use mocks or static analysis. Never treat a successful mock
test as evidence of hardware functionality.
