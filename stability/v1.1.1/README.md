# RRMODS v1.1.1 hardware-test package

For Pioneer XDJ-RR firmware 1.08. Built from the `fix/stability` branch, source commit
`e0e1d346ad26a47bcac3388f40d77309536853c0`.

Updated 2026-12-22: adds the Color FX switch-off and Backspin / Rev Roll fixes. The build ID is
still `v1.1.1`, so check the SHA-256 below to tell it from the 2026-12-21 package.

The ZIP contains `autoexec.bin`, `RRMODS.txt`, the v1.1.1 user manual, `LICENSE`, and
`THIRD_PARTY_NOTICES.md`. The build ID is `v1.1.1`.

Software checks: all 60 ARM/QEMU modes passed in one run; 44 FLAC checks passed on macOS
(UBSan, Guard Malloc) and Linux (ASan/UBSan); Linux TSan reported zero races in all four
race suites; Studio 177/177 passed. Device glibc 2.13 imports and the encrypted payload
were verified.

**Hardware testing is still needed. This package has not run on an XDJ-RR.** The 2026-12-21 package
had an initial run only.

SHA-256:

```
704b0e179d1aa1bbf4a98a8cabd1950c172d59000553384dbdc98abb027f10e2  RRMODS-v1.1.1.zip
```
