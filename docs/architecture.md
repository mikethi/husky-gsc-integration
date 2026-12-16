# Integration architecture

## Required layers

1. Zuma GSA parent device:
   - target-compatible matching;
   - mailbox resource and interrupt description;
   - S2MPU and DMA configuration;
   - safe probe, suspend, timeout and removal behavior.

2. GSA mailbox interface:
   - serialized command submission;
   - bounded completion behavior;
   - DMA ownership and mapping;
   - error propagation and wedged-controller handling.

3. GSC child device:
   - child enumeration from the GSA parent;
   - GSC mailbox command handling;
   - character-device lifecycle;
   - serialized shared-buffer access.

4. Userspace ABI:
   - stable ioctl definitions;
   - fixed-width fields and layout assertions;
   - compat ABI review;
   - strict input and output length validation.

5. Omamobile userspace:
   - explicit capability detection;
   - no assumption that device-node presence means operations are safe;
   - mockable error handling and policy.

## Reference ABI observations

The Google reference UAPI defines a TPM datagram structure and a NOS
call structure containing a userspace buffer address, request length,
and reply length/status fields.

The target 64-bit NOS structure was assessed as 24 bytes. Verify with
compile-time assertions and userspace ABI tests rather than relying
solely on this observation.

The reference driver uses a page-sized coherent shared buffer.
Use PAGE_SIZE rather than hardcoding a page size.

## Critical review items

- Validate firmware-returned reply length before copying to userspace.
- Review ioctl direction and copy-back semantics.
- Review 32-bit compat behavior.
- Review one-open-client and shared-buffer locking.
- Review DMA mapping against the correct parent device.
- Review teardown and in-flight request behavior.
- Do not import an unbounded mailbox wait into the target driver.
