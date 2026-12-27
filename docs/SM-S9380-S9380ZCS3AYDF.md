# SM-S9380 / S9380ZCS3AYDF porting record

Port of the Galaxy S25 Ultra China (CHC) firmware to the
Root-My-Galaxy-Payloads target-profile format. **Device-tested
2026-12-25**: temporary root and KernelSU late-load verified on a real
SM-S9380 (see Hardware validation below). Every number below is derived
from the exact raw kernel Image supplied in issue #278, and the
timing/gate parameters started from the pa3q-S938BXXS5AYG2 6.6.30
reference profile, then were tuned from on-device logs.

## Evidence

| Field | Value |
| --- | --- |
| Model | `SM-S9380` (CHC) |
| Device codename | `pa3q` (product `pa3qzcx`) |
| Firmware | `S9380ZCS3AYDF` |
| Build fingerprint | `samsung/pa3qzcx/pa3q:15/AP3A.240905.015.A2/S9380ZCS3AYDF_CHC3AYDF:user/release-keys` |
| Kernel release | `6.6.30-android15-8-2179374-abogkiS9380ZCS3AYDF-4k` |
| Compiler | Android clang 18.0.0 (r510928), PGO+BOLT+LTO+MLGO |
| boot.img | 101,122,048 bytes, SHA-256 `86ceeabdd0e5ab2490928842ff73da869e9f0c0b1445f3a04760f1df2fcdf699` |
| raw ARM64 Image | 37,419,520 bytes (`0x23afa00`), SHA-256 `34900fcd3075425929d2208f340701af16f8bef8ffe572ec070af9410adb20da` |
| Image header | `text_offset 0`, `image_size 0x2630000`, `flags 0xa` |
| BTF blob | `[0x174af54, 0x1d1051a)`, `type_len 0x363b48` (3,554,120), `str_len 0x261a66` (2,497,126) |
| IKCONFIG | gzip blob at `0x1167f00`..`0x11732b0` (212,583 bytes decompressed) |
| kallsyms | 108,056 symbols; token table `0x14fdf40`, index `0x14fe2c8`, offsets `0x14fe4c8` |

The BTF offset quoted in the material inventory (`0x174bf54`) is off by
`0x1000`; the validated blob starts at `0x174af54` and its lengths match the
inventory exactly.

Kernel configuration facts taken from IKCONFIG: `CONFIG_MODVERSIONS=y`,
`CONFIG_MODULE_FORCE_LOAD` **not** set, `CONFIG_KASAN=y`,
`CONFIG_KASAN_HW_TAGS=y`, `CONFIG_ARM64_MTE=y`, `CONFIG_SLUB=y`,
`CONFIG_ARM64_VA_BITS=39`, `CONFIG_PAGE_SIZE=4K`, `CONFIG_PREEMPT=y`.

## Symbol offsets

Recovered with a kallsyms pass over the raw Image (symbol count matches the
preview's 108,056). All twelve preview symbols reproduce exactly, including
`commit_creds 0x000e2598`, `prepare_kernel_cred 0x000e2ce8`,
`remove_waiter 0x010a2e5c`, `rt_mutex_start_proxy_lock 0x010a2dc4`,
`rt_mutex_adjust_prio_chain 0x010a35d4`.

| Macro | Symbol / derivation | Offset |
| --- | --- | ---: |
| `KIMAGE_TEXT_BASE` | `_text` link base (verified through stored pointers) | `0xffffffc080000000` |
| `CALL_USERMODEHELPER_EXEC_WORK_OFF` | `call_usermodehelper_exec_work` | `0x000cf408` |
| `NOOP_LLSEEK_OFF` | `noop_llseek` | `0x003a4694` |
| `COPY_SPLICE_READ_OFF` | `copy_splice_read` (6.6 successor of `generic_file_splice_read`) | `0x003f10e4` |
| `CONFIGFS_READ_ITER_OFF` | `configfs_read_iter` | `0x0046e5f8` |
| `CONFIGFS_BIN_WRITE_ITER_OFF` | `configfs_bin_write_iter` | `0x0046eb24` |
| `ASHMEM_IOCTL_OFF` | `ashmem_ioctl` | `0x00cce30c` |
| `ASHMEM_COMPAT_IOCTL_OFF` | `compat_ashmem_ioctl` | `0x00cce9c8` |
| `ASHMEM_MMAP_OFF` | `ashmem_mmap` | `0x00ccea1c` |
| `ASHMEM_OPEN_OFF` | `ashmem_open` | `0x00ccec3c` |
| `ASHMEM_RELEASE_OFF` | `ashmem_release` | `0x00ccecc4` |
| `ASHMEM_SHOW_FDINFO_OFF` | `ashmem_show_fdinfo` | `0x00cced50` |
| `ANON_PIPE_BUF_OPS_OFF` | `anon_pipe_buf_ops` | `0x0118e0c8` |
| `ASHMEM_FOPS_OFF` | `ashmem_fops` | `0x0133b148` |
| `KMALLOC_CACHES_OFF` | `kmalloc_caches` | `0x016c51b0` |
| `SYSTEM_UNBOUND_WQ_OFF` | `system_unbound_wq` | `0x02149e60` |
| `INIT_TASK_OFF` | `init_task` | `0x0215cd00` |
| `ASHMEM_MISC_OFF` | `ashmem_misc` (singular on this kernel) | `0x02329ee0` |
| `ASHMEM_MISC_FOPS_OFF` | `ashmem_misc + 0x10` (`miscdevice.fops`) | `0x02329ef0` |
| `ROOT_TASK_GROUP_OFF` | `root_task_group` | `0x023bed00` |
| `SELINUX_ENFORCING_OFF` | `selinux_state + 0x0` (`enforcing` is the first BTF member) | `0x02420e98` |
| `SYSCTL_BOOTID_OFF` | `sysctl_bootid` | `0x024c2f28` |
| `SLIDE_NFULNL_LOGGER_OBJECT_OFF` | `nfulnl_logger` | `0x02151270` |
| `SLIDE_NFULNL_LOGGER_NAME_OFF` | `*(u64) nfulnl_logger` -> `"nfnetlink_log"` | `0x016559de` |
| `SLIDE_RANDOM_TABLE_BOOT_ID_DATA_PTR_OFF` | `random_table[4].data` (`boot_id` entry) | `0x022e75e8` |
| `SLIDE_TRACEFS_EVENT_ID` | `20 + (__event_sched_blocked_reason - __start_ftrace_events)/8` | `109` |
| `SLIDE_TRACEFS_WORKER_CALLER_OFF` | insn after `bl schedule` in `worker_thread` | `0x000d7ca0` |
| `SLIDE_PSELECT_WORD_SHIFT` | see disassembly note below | `0` |
| `SLIDE_RB_PARENT_TYPE_RESTORE` | qword at `nfulnl_logger + 8` (`type = NF_LOG_TYPE_ULOG`) | `1` |

Verification against stored data in the raw Image:

- `*(u64 *)(ashmem_misc + 0x10) == ashmem_fops` (`0xffffffc08133b148`).
- `*(u64 *)nfulnl_logger` points at `"nfnetlink_log"`; `*(u64 *)(nfulnl_logger + 0x10)`
  equals `nfulnl_log_packet`; `loggers` (`0x021511b8`) + `0xb8` == `nfulnl_logger`.
- `random_table` starts at `0x022e74e0`; entry 4 is `boot_id`
  (`0x022e75e0`) and its `data` field at `0x022e75e8` holds `sysctl_bootid`.
- `init_task.comm == "swapper"`, `init_task.sched_task_group == root_task_group`.

## BTF structure layouts

All layouts below were read from the target's own BTF (raw bits offsets,
`bytes = bits_offset / 8`); every value is byte aligned. They are identical
to the pa3q-S938BXXS5AYG2 6.6.30 reference layouts.

```text
struct file_operations size 0x108
  owner 0x00 llseek 0x08 read 0x10 write 0x18 read_iter 0x20 write_iter 0x28
  unlocked_ioctl 0x48 compat_ioctl 0x50 mmap 0x58 open 0x68 release 0x78
  splice_read 0xb8 show_fdinfo 0xd8

struct task_struct
  usage 0x40 prio 0x84 normal_prio 0x8c sched_task_group 0x348
  mm 0x5a0 active_mm 0x5a8 real_cred 0x818 cred 0x820 comm 0x830
  pi_lock 0x90c pi_waiters 0x920 pi_top_task 0x930 pi_blocked_on 0x938

struct cred
  uid 0x08 gid 0x0c suid 0x10 sgid 0x14 euid 0x18 egid 0x1c fsuid 0x20
  fsgid 0x24 cap_inheritable 0x30 cap_permitted 0x38 cap_effective 0x40
  cap_bset 0x48 cap_ambient 0x50

struct rt_mutex_waiter size 0x70
  tree 0x00 (entry 0x00, prio 0x18, deadline 0x20)
  pi_tree 0x28 (entry 0x28, prio 0x40, deadline 0x48)
  task 0x50 lock 0x58 wake_state 0x60 ww_ctx 0x68

struct page / struct slab size 0x40
  compound_head 0x08 (page union), slab_cache 0x08 (struct slab),
  page_type 0x30

struct configfs_buffer size 0x80
  page 0x10 needs_read_fill 0x50 bin_buffer 0x58 bin_buffer_size 0x60
  cb_max_size 0x64

struct work_struct  data 0x00 entry 0x08 func 0x18
struct pool_workqueue  pool 0x00 wq 0x08 work_color 0x10 refcnt 0x18
  nr_in_flight 0x1c nr_active 0x5c max_active 0x60
struct worker_pool  worklist 0x28 nr_idle 0x3c
struct workqueue_struct  dfl_pwq 0xb0
struct miscdevice  fops 0x10
struct nf_logger  name 0x00 type 0x08 logfn 0x10 me 0x18
```

`sizeof(struct skb_shared_info) == 0x168` (360), so
`SKB_DATA_ALIGN(360) = 0x180` and `SKB_MAX_HEAD(0) = 0x1000 - 0x180 = 0xe80`;
`SKB_DATA_DELTA = -0xe80` (same as the pa3q reference).
The `kmalloc_cache_type` BTF enum gives `KMALLOC_CGROUP = 2`,
`NR_KMALLOC_TYPES = 3`.

## KASLR slide derivation

- `__start_ftrace_events = 0x0210fd10`,
  `__event_sched_blocked_reason = 0x0210ffd8`; difference `0x2c8` = 89
  eight-byte entries (zero-based). Android 15 6.6 `enum trace_type` from
  `kernel/trace/trace.h` ends at `__TRACE_LAST_TYPE = 20`, so
  `SLIDE_TRACEFS_EVENT_ID = 20 + 89 = 109`.
- `worker_thread` (`0x000d7c04`) executes one `bl schedule` at `0x000d7c9c`;
  the saved return PC is `0x000d7ca0`.
- pselect stack geometry (stack pointer `E` at entry to the syscall wrapper):
  `__arm64_sys_pselect6` allocates `0x90`; `core_sys_select` allocates
  `0x1f0` and its on-stack `stack_fds` buffer starts at `sp + 0x80`, hence
  `E - 0x90 - 0x1f0 + 0x80 = E - 0x200`.
  `__arm64_sys_futex` allocates `0x70`; `do_futex` allocates `0x60`;
  `futex_wait_requeue_pi` allocates `0x1c0` and places `struct rt_mutex_waiter`
  at `sp + 0x90` (`rt_mutex_wait_proxy_lock(..., &rt_waiter)`), hence
  `E - 0x70 - 0x60 - 0x1c0 + 0x90 = E - 0x200`.
  The stale waiter therefore coincides with the first logical fd-set qword:
  `SLIDE_PSELECT_WORD_SHIFT = 0`.

## P0 fingerprint

`p0_fingerprint.h` was generated from this raw Image with probe offset
`0x1f0000` (rows map actual slide to `Image[0x1f0000 - slide]` at page
offsets `0x000, 0x200, ..., 0xe00`). All 256 qwords were re-read from a
newly opened Image handle and matched. Compared with the pa3q-S938BXXS5AYG2
table, 8 of 256 words differ (`0x000000`/word 3, `0x090000`/word 7,
`0x0a0000`/word 3, `0x0e0000`/word 1, `0x170000`/word 2, `0x190000`/word 5 and 6,
`0x1c0000`/word 2), confirming the tables are distinct and device specific.

## Values carried over from the pa3q-S938BXXS5AYG2 reference

These are not derivable from the `boot.img` alone and were copied from the
sibling pa3q 6.6.30 profile; they were confirmed on hardware during the
2026-12-25 validation run, and the race/gate delays were then tuned from
on-device logs:

- `P0_KERNEL_PHYS_LOAD = 0xa8000000` (all pa3q 6.6.30/6.6.98 profiles use
  this value; the bootloader archive was not available for this port).
- `KIMAGE_VIRTUAL_BASE_MIN/MAX`, the `APP_PAYLOAD` race/gate delays
  (`ROUTE_WAIT_SECONDS`, `PSELECT_ENTER_DELAY_USEC`,
  `SLIDE_PHYSICAL_SLOT_DELAYS_USEC`, `SLIDE_VIRTUAL_BASE_DELAY_USEC`,
  `APP_PAYLOAD_ATTEMPT_DELAYS_USEC`, `SLIDE_KSNITCH_*`, `SLIDE_BANK_*`,
  `P0_ORACLE_*`).
- `SLIDE_P0_OFFSET_CANDIDATES` order (ascending 0x000000..0x1f0000, same as
  the reference candidate list).

## Build verification

Built locally with Android NDK 28.2.13676358 (clang 19.0.1) using the
Makefile's flags (the Makefile's linux-x86_64 toolchain path was overridden
for the Windows host):

```text
build/pa3q-S9380ZCS3AYDF/cve-2026-43499            106,048 bytes
build/pa3q-S9380ZCS3AYDF/cve-2026-43499-app.so     130,256 bytes
build/pa3q-S9380ZCS3AYDF/cve-2026-43499-root        27,056 bytes
build/pa3q-S9380ZCS3AYDF/cve-2026-43499-app.release.so 95,312 bytes (<= 104,128 limit)
```

No warnings or errors. The app artifact was built with
`-DAPP_PAYLOAD=1 -O2 -fPIC` exactly like the `Makefile` `APP_PRELOAD` rule.
The initially ported artifact was 130,256 bytes (SHA-256
`18971ee6b0346103ba757b0569bfd92378df5b70bcf70a7a34f1dfff9f75b04a`); it
was rebuilt with the on-device tuned delays and 5-attempt slot retries to
the shipped `artifacts/pa3q-S9380ZCS3AYDF/cve-2026-43499-app.so`
(130,576 bytes, SHA-256
`b06d2dcede8957fd68251a74a239c3d5e8c87d5ff60fb710e1a59384f19276a9`).
The 2026-12-27 v8 rebuild (130,952 bytes, SHA-256
`9fe73915bc79521a8bfa1e379bc715279b7437b47147fc4c0f009c44e274741f`)
sweeps the attempt-level delay (15/20/25/30/35 ms) across attempts instead
of in-process slot retries (which never produced a window hit in any stored
log), makes clean window=0 misses retryable (dirty cleared after a verified
oracle restore, writer_started only set after the fops trigger actually
wrote) and allows 3 fops-stage attempts.

## Feed entry (proposed)

The profile is **not** in `support/targets-v3.json` yet. Append this entry
after review:

```json
    {
      "payloadId": "pa3q-S9380ZCS3AYDF",
      "displayName": "Galaxy S25 Ultra China | Kernel 6.6.30 (S9380ZCS3AYDF)",
      "models": [
        "SM-S9380"
      ],
      "kernelVersions": [
        "6.6.30"
      ],
      "exploit": {
        "url": "https://raw.githubusercontent.com/BuSung-dev/Root-My-Galaxy-Payloads/main/artifacts/pa3q-S9380ZCS3AYDF/cve-2026-43499-app.so",
        "size": 130952
      },
      "kernelsu": {
        "url": "https://raw.githubusercontent.com/BuSung-dev/Root-My-Galaxy-Payloads/main/kernelsu/ksud-s25u-kdp",
        "size": 6407096
      }
    }
```

## Virtual-base oracle follow-up (2026-12-25 device attempt)

The first on-device run of this profile reached `misc_open` and died with
`CFI failure at misc_open+0x11c (target: 0xffffffc080ccec3c; expected type: 0x8f07ca55)`.
The register readback showed the runtime image base was `0xffffffe6e0e00000`
(virtual slide `0x2660e00000`, 2 MB aligned), while the fake fops `open`
pointer held the link-time address (slide 0): the physical P0 fingerprint
oracle matched slide `0x000000` and `slide_commit_stext(KIMAGE_TEXT_BASE + 0,
"physical")` was used instead of the virtual-base oracle.

`src/slide_app.c` now calls `slide_leak_virtual_base(offset)` (after
`reset_pipe_attempt()`) when `APP_PHYS_VIRTUAL_BASE_ORACLE` is enabled,
instead of `slide_commit_stext(KIMAGE_TEXT_BASE + offset, "physical")`, so the
first attempt resolves the real 2-MB-aligned virtual base in the same
process. The app artifact was rebuilt with this change
(130,256 bytes, SHA-256
`18971ee6b0346103ba757b0569bfd92378df5b70bcf70a7a34f1dfff9f75b04a`).

## Hardware validation (2026-12-25)

Verified on a real SM-S9380 (CHC, `S9380ZCS3AYDF`, kernel 6.6.30):

- The exploit completes and temporary (bootstrap) root is obtained
  (`uid 2000 -> 0`).
- KernelSU late-load works end to end: the module loads, KernelSU
  Manager shows the loaded version, and `su` is granted. The QBANIN
  6.6.127-vermagic `ksud-s25u-kdp` pair therefore works on this 6.6.30
  kernel via the manual relocation loader.
- Testing was done from the shell context (Shizuku, uid 2000).
  Unprivileged app-domain runs miss the pselect race windows more
  often on this device, so several attempts may be needed.

## Field statistics (2026-12-25 .. 2026-12-27)

Aggregated from the install-history logs of 84 recorded runs on the same
SM-S9380 (70 Failed, 13 Succeeded, 1 interrupted by a reboot):

- 535 preload attempts in total; only 72 of them (13.5%) opened at least
  one pselect window at all. 70 of 84 runs failed.
- Funnel over the 535 attempts: 65 completed all four physical slots, 30
  resolved the virtual kernel base, 30 reached the fops trigger and 14
  completed the exploit (one of those 14 then failed while staging
  `ksud` from the app domain on 2026-12-25).
- The first attempt of a run is far more likely to hit than every later
  attempt of the same run. In the v8 runs (attempt-level delay sweep
  15/20/25/30/35 ms): first attempt 5/11 (45%), later attempts 4/168
  (2.4%). Earlier runs whose first attempt used 25 ms: 34/62 (55%).
  Later attempts by delay (all eras): 20 ms 13/115 (11.3%), 25 ms
  14/224 (6.3%), 30 ms 2/48 (4.2%), 35 ms 1/29 (3.4%), 15 ms 0/28.
  In-process slot retries (v5-v7, `write attempt=2/5..5/5`) never
  produced a window hit in any stored log.
- 10 of the 13 successful runs succeeded on attempt 1; the rest needed
  attempts 2, 6, 9 and 12. Two v8-era successes: attempt 1 at 15 ms and
  attempt 12 at 20 ms.
- An attempt that wins the physical slots still has to win the
  virtual-base gate and the fops trigger; both were observed to miss at
  the same delay right after a physical hit (e.g. 09:31:01: three
  physical hits, one virtual/fops reach, `cfi step=8` after
  `triggered=1`, which then tripped `stack writer ran; refusing retry
  on this boot`).
- `install-history` logs occasionally contain the whole attempt list
  twice (the error text wraps the same log again), so attempt counts
  must be de-duplicated when parsing.

## Open items

- Reboot reproducibility / success-rate tuning in the app domain.
- `vendor_boot.img` / bootloader archive not provided; `P0_KERNEL_PHYS_LOAD`
  is assumed from the pa3q family.
- The KernelSU late-load pair (`ksud-s25u-kdp` / `s25u-kdp.ko`) in the feed
  is still the QBANIN 6.6.127-4k one, whose vermagic does not match 6.6.30;
  it relies on the kallsyms-aware manual relocation loader and was
  validated on 6.6.30 hardware on 2026-12-25 (see above). The later
  v3.3.2 (32767) validation used a locally built Samsung-patched KernelSU
  module and `ksud` (6,196,216 bytes) matched to this exact 6.6.30 vermagic;
  that build is not part of this repository/feed yet.
