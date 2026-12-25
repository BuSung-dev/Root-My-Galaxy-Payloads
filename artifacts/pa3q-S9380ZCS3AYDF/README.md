# pa3q-S9380ZCS3AYDF app payload (device-tested)

Galaxy S25 Ultra China `SM-S9380`, firmware `S9380ZCS3AYDF`, kernel
`6.6.30-android15-8-2179374-abogkiS9380ZCS3AYDF-4k`.

This artifact was built from the `src/targets/pa3q-S9380ZCS3AYDF` profile
with the repository `Makefile` flags (`-DAPP_PAYLOAD=1 -O2 -fPIC -shared`)
using Android NDK 28.2.13676358 (clang 19.0.1) on Windows. It was verified
on a real SM-S9380 on 2026-12-25 (temporary root and KernelSU late-load;
see `docs/SM-S9380-S9380ZCS3AYDF.md`). It is not in `support/targets-v3.json`
yet.

| File | Size | SHA-256 |
| --- | ---: | --- |
| `cve-2026-43499-app.so` | 130,576 | `b06d2dcede8957fd68251a74a239c3d5e8c87d5ff60fb710e1a59384f19276a9` |

Derivation and validation notes: `docs/SM-S9380-S9380ZCS3AYDF.md`.
