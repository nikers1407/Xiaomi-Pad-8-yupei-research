# Archive verification

All six original attachments were hashed locally with sha256sum and git hash-object. All six remote Git blob identifiers match the original local blob identifiers after restoring newline bytes in cpu_info.txt and kernel_config.txt. Original SHA-256 values are recorded in raw/SHA256SUMS. Remote equivalence was verified by Git blob identity, not by independently hashing downloaded remote bytes with SHA-256.

- kernel_config.txt: Git blob `23f1281386ad11e312319f2f3e09a647cb6b4719`
- vendor_modules.txt: Git blob `20522a235bde72c8323f7c29a5019afd99f4e062`
- loaded_modules.txt: Git blob `bb60c2e237a3b5ec7556b2bec52b3c60e5b5d0f0`
- firmware_info.txt: Git blob `bc32e6fac340536f7d78be46c6c98d8c820c9312`
- cpu_info.txt: Git blob `102ad2e4c74188c6cacb646dc904e70116be08b2`
- partition_info.txt: Git blob `1526523cf32176ff9c8ea7f42f74fbce2fc3f66d`

Run `cd diagnostics/raw && sha256sum -c SHA256SUMS` to independently verify the archive.

## Final double SHA-256 verification

The original attachment SHA-256 values were recalculated locally with sha256sum. Each of the six remote UTF-8 files was fetched separately twice and hashed with a SHA-256 implementation self-tested against the standard abc vector. All 12 comparisons matched the original hashes in raw/SHA256SUMS. This supersedes the earlier limitation concerning independent remote SHA-256 verification. No discrepancies remain in these six files.
