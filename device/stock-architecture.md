# Stock architecture

Owner ADB capture, 2026-11-30, following factory reset.

- Active slot: _a
- System build: OS4.0.2.0.XPZMIXM, Android 17
- Vendor, ODM, system_dlkm and vendor_dlkm fingerprints: OS4.0.1.1.XPZMI, Android 15
- Product first API level: 36
- Board first API level and vendor API level: 202404
- CPU: eight reported processors, implementer 0x41; processors 0–6 part 0xd81, processor 7 part 0xd82; revision 1.
- CPU feature flags include paca, pacg and bti.
- Partition listing confirms paired boot, init_boot, vendor_boot, recovery and vbmeta names, plus super and userdata.
- /proc/partitions and modules.dep reads denied; partition symlink listing succeeded. No partition contents inspected.
- Older ROM archives no longer located on device after factory reset; comparison pending.

These observations do not establish root or rollback compatibility.
