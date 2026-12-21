# RRMODS v1.1.1 hardware-test package

For Pioneer XDJ-RR firmware 1.08. Built from the `fix/stability` branch, source commit
`1adeca4d182d34accedc6497a4947a7413c9ea41` (the README-only commit on top of the tested
source tree).

The ZIP contains `autoexec.bin`, `RRMODS.txt`, the v1.1.1 user manual, `LICENSE`, and
`THIRD_PARTY_NOTICES.md`. The build ID is `v1.1.1`.

Software checks: all 60 ARM/QEMU modes passed in one run; 44 FLAC checks passed on macOS
(UBSan, Guard Malloc) and Linux (ASan/UBSan); Linux TSan reported zero races in all four
race suites; Studio 177/177 passed. Device glibc 2.13 imports and the encrypted payload
were verified.

**Hardware testing is still needed. This package has not run on an XDJ-RR.**

SHA-256:

```
58546c80482e1a7f295b393d3d4331e72eb9caae634e6864876223b0c85c0d10  RRMODS-v1.1.1.zip
```
