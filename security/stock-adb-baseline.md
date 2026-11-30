# Stock ADB baseline

Owner reports factory reset, no root or KernelSU. Observed on 2026-11-30:

- ADB UID/GID: 2000 (shell)
- SELinux context: u:r:shell:s0
- SELinux: Enforcing
- Verified Boot: green
- vbmeta device state: locked
- flash.locked: 1
- ro.debuggable: 0
- ro.secure: 1
- command -v su: no output

These observations are consistent with a stock production system but do not independently establish absence of all modifications.
