# pa3q-S9380ZCS3AYDF app payload (static, not yet device-tested)

Galaxy S25 Ultra China `SM-S9380`, firmware `S9380ZCS3AYDF`, kernel
`6.6.30-android15-8-2179374-abogkiS9380ZCS3AYDF-4k`.

This artifact was built from the `src/targets/pa3q-S9380ZCS3AYDF` profile
with the repository `Makefile` flags (`-DAPP_PAYLOAD=1 -O2 -fPIC -shared`)
using Android NDK 28.2.13676358 (clang 19.0.1) on Windows. It has not been
executed on a device and is intentionally not in `support/targets-v3.json`.

| File | Size | SHA-256 |
| --- | ---: | --- |
| `cve-2026-43499-app.so` | 130,432 | `b6e2fbc89557d0c36e39041ac9cbf7cf26fd903c1ee438073608dba5285cedb2` |

Derivation and validation notes: `docs/SM-S9380-S9380ZCS3AYDF.md`.
