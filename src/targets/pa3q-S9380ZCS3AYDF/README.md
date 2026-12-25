# pa3q-S9380ZCS3AYDF target profile

Galaxy S25 Ultra China (`SM-S9380`, CHC) build `S9380ZCS3AYDF`, kernel
`6.6.30-android15-8-2179374-abogkiS9380ZCS3AYDF-4k`, Android 15.

This profile was derived offline from the exact `boot.img` supplied in
Root-My-Galaxy issue #278 (kernel SHA-256
`34900fcd3075425929d2208f340701af16f8bef8ffe572ec070af9410adb20da`).
**Device-tested 2026-12-25** on a real SM-S9380: temporary root and
KernelSU late-load verified end to end (shell/Shizuku context; app-domain
race windows are less reliable and may need several attempts). The
offsets and layouts are static derivations from the boot image, and the
race/gate timing parameters started from the pa3q-S938BXXS5AYG2 6.6.30
reference profile, then were tuned from on-device logs.

Key differences from the pa3q-S938BXXS5AYG2 reference kernel: the whole
symbol map differs (this is a CHC build with its own config), while the
BTF structure layouts (`file_operations`, `task_struct`, `rt_mutex_waiter`,
`page`/`slab`, `workqueue`, `configfs_buffer`) and both KASLR slide knobs
(`event 109`, `worker caller 0x000d7ca0`, pselect shift 0) match the pa3q
6.6.30 family.

The P0 fingerprint table was generated from the exact raw Image at probe
offset `0x1f0000`; all 256 qwords were read back from the Image after
generation.

Detail and derivations: `docs/SM-S9380-S9380ZCS3AYDF.md`.
Use only on this exact firmware/build (`SM-S9380`, kernel `6.6.30`).
