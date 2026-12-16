# Source provenance and pinned references

Generated: 2026-12-16T00:24:44Z

## Omamobile kernel upstream

- Repository: https://github.com/derekross/linux-omamobile.git
- Branch reviewed: omamobile
- Reviewed commit: `ec98bdbef9ba39686b8fdf6748914d31b2089178`
- Purpose: target integration base and current GSA implementation.

Do not silently substitute a different commit. Recheck upstream history
and source compatibility before rebasing project patches.

## Google-derived reference kernel

- Repository: https://github.com/kerneltoast/android_kernel_google_tensynos
- Pinned commit: `af5c65b9547a9f33c5f566430d0434aecab5a8b5`
- Purpose: reference implementation and board description comparison.

Relevant paths:

- `google-modules/soc/gs/include/uapi/linux/gsc.h`
- `google-modules/soc/gs/drivers/soc/google/gsa/gsa_gsc.c`
- `google-modules/soc/gs/drivers/soc/google/gsa/gsa_mbox.c`
- `google-modules/soc/gs/drivers/soc/google/gsa/gsa_core.c`
- `google-modules/soc/gs/drivers/soc/google/gsa/gsa_mbox.h`
- `google-devices/zuma/dts/zuma-gsa.dtsi`
- `google-devices/shusky/dts/zuma-shusky-gsa-gsc.dtsi`

Reference source is not automatically suitable for direct copying.
Preserve original license headers and review applicable licensing before
redistribution or porting.

## Reference findings to revalidate

- Google GSA parent compatible: `google,gs101-gsa-v1`.
- Google GSC child compatible: `google,gs101-gsa-gsc-v1`.
- Reference GSA mailbox base: `0x16490000`.
- Reference Husky GSC interrupt uses GPA6 line 1 / XEINT_9.
- Reference GSC mailbox commands: hard reset 60, TPM datagram 61,
  NOS call 65.
- Reference UAPI uses ioctl magic `c`, command numbers 1, 2, 3.
- Reference NOS reply length requires validation before copying data
  back to userspace; returned length must not exceed allocated buffer.

These are reference-tree findings, not confirmed target hardware values.
