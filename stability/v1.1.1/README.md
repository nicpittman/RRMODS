# RRMODS v1.1.1 hardware-test package

For Pioneer XDJ-RR firmware 1.08. Built from the `fix/stability` branch, source commit
`8de51669626020ff41873af860736ea3d01b1962`.

Updated 2026-12-24: the AUX and mic EQ knobs leave the effects alone until each has been turned to
its centre once (likely cause of the weak Dub Echo, issue #2). The build ID is still `v1.1.1`, so
check the SHA-256 below to tell it from the 2026-12-21 and 2026-12-22 packages.

The ZIP contains `autoexec.bin`, `RRMODS.txt`, the v1.1.1 user manual, `LICENSE`, and
`THIRD_PARTY_NOTICES.md`. The build ID is `v1.1.1`.

Software checks: all 60 ARM/QEMU modes passed in one run; the host suites passed on macOS (UBSan,
Guard Malloc) and Linux (ASan/UBSan); Linux TSan reported zero races in all four race suites;
Studio 177/177 passed (one Studio test had to turn the knobs through their centre first). Device glibc 2.13 imports and the encrypted payload
were verified.

**Hardware testing is still needed. This package has not run on an XDJ-RR.** The 2026-12-21 package
had an initial run only.

SHA-256:

```
d75917d720617b1f173f16ff55100924378c7d055eea685f36bcd7ed38a857cf  RRMODS-v1.1.1.zip
```
