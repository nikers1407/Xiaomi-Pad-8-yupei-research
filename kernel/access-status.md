# Kernel diagnostic access

Owner ADB observations, 2026-11-30:
- `/proc/config.gz`: readable, compressed size 45748 bytes.
- `/sys/kernel/kheaders.tar.xz`: permission denied; availability not established.
- `/vendor/lib/modules`: symbolic link to `/vendor_dlkm/lib/modules`.
- `/vendor_dlkm/lib/modules`: directory metadata readable.
- `/system_dlkm/lib/modules`: permission denied.

No permission changes were attempted.
