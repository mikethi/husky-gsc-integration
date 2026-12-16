# Reference file manifest

The following upstream files are the review targets. Their authoritative
contents remain at the pinned repositories and commits in
`docs/source-provenance.md`.

| Purpose | Path |
|---|---|
| GSC UAPI | google-modules/soc/gs/include/uapi/linux/gsc.h |
| GSC proxy | google-modules/soc/gs/drivers/soc/google/gsa/gsa_gsc.c |
| GSA mailbox | google-modules/soc/gs/drivers/soc/google/gsa/gsa_mbox.c |
| GSA core | google-modules/soc/gs/drivers/soc/google/gsa/gsa_core.c |
| Mailbox header | google-modules/soc/gs/drivers/soc/google/gsa/gsa_mbox.h |
| Zuma GSA parent DTS | google-devices/zuma/dts/zuma-gsa.dtsi |
| Husky GSC child DTS | google-devices/shusky/dts/zuma-shusky-gsa-gsc.dtsi |

Do not copy source files into this repository without preserving their
license and provenance information.
