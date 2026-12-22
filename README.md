# lineage_patches

Patches for the LineageOS source tree that the a9y18qlte builds carry on top of the stock repos. Apply each one with `git -C <repo> apply <patch>` before building.

| Patch | Repo | Based on | What it does |
|---|---|---|---|
| `bootable_recovery/0001-Send-reboot-bootloader-and-fastboot-to-fastbootd.patch` | `bootable/recovery` | `lineage-24.0` at `1cdebe40` | `write_reboot_bootloader()` requests recovery with `--fastboot`, so `adb reboot bootloader` and `adb reboot fastboot` enter fastbootd. Samsung's bootloader only acts on a `boot-recovery` BCB and has no fastboot. |
| `packages_modules_adb/0001-Start-adbroot_service-lazily.patch` | `packages/modules/adb` | `lineage-24.0` at `a9c93821` | `adbroot_service` becomes a lazy AIDL service that exits after being disabled; `adbd` waits for it. |
| `frameworks_base/0001-Wait-for-the-adbroot-service.patch` | `frameworks/base` | `lineage-24.0` at `1688fd18778d` | `AdbRootService` waits for `adbroot_service` instead of failing when it is not running yet. |

The two adb patches belong together; they are diffs of the working tree on the commits listed. Ported for `lineage-24.0`.
| `packages_modules_Connectivity/0001-bpf-Allow-5.10-kver_override-on-26Q3-and-gate-sockops.patch` | `packages/modules/Connectivity` | `seventeen-qpr2` | Relaxes `NetBpfLoad` 26Q3+ `5.15` kernel check to allow `ro.bpf.kver_override=5.10.239`, and gates `prog_netd_sockops_prog` attach/query on `kver >= 5.15`. |
