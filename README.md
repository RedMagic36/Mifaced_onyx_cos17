# Mifaced_onyx_cos17

Restoration of Xiaomi MiFace / MiTEE face unlock on the Poco F7 (`onyx`)
running the ColorOS 17 port (`CPH2745IN`, Android 17).

This repository is a standalone extraction of the MiFace/MiTEE work: payload
artifacts, SELinux policy/contexts, and the HOS 4 `libmiface.so` compatibility
patches needed to make enrollment, progress UI and face unlock work with the
ColorOS 17 biometric framework.

The payload comes from the HOS 4 (`OS4.0.2.0.XOLMIXM`) MiFace/MiTEE files and
is folded directly into `/odm` and `/vendor` artifacts (no KernelSU module
overlay, no `service.sh`/`post-fs-data.sh`, no `sepolicy.rule` copy).

## Repository layout

`artifacts/` mirrors the target partitions:

- `odm/bin/hw/mifaced` (`hal_allocator_default_exec`, 0755)
- `odm/bin/tee-supplicant` (`tee_exec`, 0755)
- `odm/bin/mitee_info` (`vendor_file`, 0755)
- `odm/bin/vendor.qti.qvirt-service_rs` (patched qcrosvm path, 0755)
- `odm/lib64/libmiface.so`, `libteecli.so`, `libdumpstateutil.so`,
  `android.hardware.biometrics.face-V4-ndk.so`,
  `vendor.qti.qvirt-V1-ndk.so` (`vendor_file`, 0644)
- `odm/mitee/ta/*.ta` — four MiTEE/face TAs (`vendor_file`, 0644)
- `odm/etc/vintf/manifest/android.hardware.biometrics.face-v4.xml`
  (`vendor_configs_file`, 0644)
- `odm/firmware/trustedvm/boot/trustedvm.{mdt,b00..b04}` — signed HOS 4
  trustedvm firmware matching the HOS 4 `vm-system/system.img` verity root hash
- `odm/firmware/vm-system/system.img.gz` — HOS 4 trustedvm rootfs containing
  `/usr/bin/TVMMink`; gzip-compressed in the repository to stay below GitHub's
  100 MB file limit. Decompress to `/odm/firmware/vm-system/system.img` when
  flashing.
- `odm/vm-systems/qcrosvm` (HOS 4 qcrosvm, 0755)
- `vendor/bin/vmmgr`, `vendor/etc/vmmgr.conf` (HOS 4 VM manager helper)
- `vendor/etc/init/miface.rc` — MiFace/MiTEE boot flow
- `vendor/etc/qvirtmgr-vndr.json` — trustedvm autostart config
- `vendor/etc/selinux/vendor_sepolicy.cil`,
  `vendor_file_contexts`, `vendor_property_contexts` — final Enforcing policy
  and labels (includes the MiFace/MiTEE rules; also carries the device's
  existing RM Tool rules from the base payload)
- `vendor_dlkm/lib/modules/{mitee_dlkm.ko,modules.dep,modules.load,modules.softdep}`
  — MiTEE kernel module staging; `vendor_dlkm` is owned/handled separately by
  the device owner
- `selinux/rmtool_rules.cil` — added rules appended to the stock vendor policy

Policy summary:

- Candidate CIL md5 `56eb6f1a7023725a7a2c83b2e03160ef`, 36269 lines,
  2405518 bytes.
- `secilc` compile gate (init arguments, `-N`): PASS (2,107,530 bytes binary
  policy).
- Full product-inclusive compile (`+ product_sepolicy.cil`): PASS
  (2,110,104 bytes).
- Added rules cover `tee_202604`, camera/secure-camera QRTR socket,
  `hal_allocator_default` devices/properties/heaps, live-boot AVCs
  (`miev_device`, `vendor_display_prop`, `permission_service`,
  `gatekeeperd -> hal_allocator_default`), `hal_graphics_allocator_service`/
  `hal_graphics_mapper_service` lookup, binder call and dmabuf fd use against
  `hal_graphics_allocator_default`, f2fs sysfs create, and `vendor_vm_mgr`
  config reads.
- `vendor_file_contexts` labels `/dev/tee[0-9]+` and `/dev/teepriv[0-9]+` as
  `tee_device`, `/odm/bin/hw/mifaced` as `hal_allocator_default_exec`,
  `/odm/bin/tee-supplicant` as `tee_exec`, and the MiFace/mitee data paths.
- `vendor_property_contexts` labels `persist.vendor.miface.*`,
  `persist.vendor.mifaced.*`, `persist.odm.radio.ntn_stack_on`,
  `ro.build.kidspace.kidfaceunlock` as `vendor_default_prop` and
  `vendor.mitee_vm.*` as `vendor_tee_listener_prop`.

## Boot flow (`vendor/etc/init/miface.rc`)

- `on post-fs-data`: creates `/data/vendor/face` (`system:system` 0775),
  `/data/vendor/mitee`, `/data/vendor/mitee/sfs_data`,
  `/mnt/vendor/persist/mitee` and `/mnt/vendor/persist/mitee/data`
  (`root:system` 0770), restores their contexts, then starts the stock disabled
  VM launcher `vendor.qvirtservice_rs`.
- `on boot`: points `/sys/module/firmware_class/parameters/path` at
  `/vendor/firmware_mnt/image/oemvm/boot`, fixes `/dev/tee0` ownership/mode to
  `root:system 0660` (the MiTEE driver creates it root-only; `mifaced` runs as
  `system`), and starts `tee-supplicant`.
- `on property:vendor.mitee_vm.boot_completed=1`: restores the firmware path to
  `/odm/firmware/o10u` and starts `mifaced`.
- `on property:sys.boot_completed=1`: fallback restore of the firmware path.
- `tee-supplicant` runs in stock `tee` (`u:r:tee:s0`, binary label `tee_exec`);
  `mifaced` runs in `hal_allocator_default` (`u:r:hal_allocator_default:s0`,
  binary label `hal_allocator_default_exec`). init restarts either daemon if it
  exits.

## HOS 4 `libmiface.so` compatibility patches (ColorOS 17)

`artifacts/odm/lib64/libmiface.so` MD5
`0f613cf1e775d05cb5959ce1b32c1f4c` carries three minimal compatibility fixes
over the HOS 4 library (MD5 `a86ede46a19e7fb7209f32040fd9b2b2`):

1. `face_engine::converter::to_acquired_info`: default unknown TA result maps to
   AIDL `AcquiredInfo.GOOD` (1) instead of `VENDOR` (23). ColorOS treats vendor
   codes as unknown enrollment help messages and cancels enrollment after five;
   standard hints (too dim, not detected, etc.) remain mapped normally.
2. Legacy `ISession.authenticate(long)` now has a valid `bti c` landing pad and
   tail-calls `authenticateWithContext`. ColorOS
   `FaceAuthenticationClientExtImpl.startHalOperation()` invokes the legacy
   method, whereas the HOS 4 stub returned error 2 / "current IFace.aidl
   version is 4".
3. Enrollment progress: a small code cave redirects `enroll_client::on_opened`
   and the algo-code-19 keep-process branch to issue
   `onEnrollmentProgress(0, remaining)` callbacks for remaining `4,3,2,1`
   (supplying the AArch64 `ScopedAStatus` return buffer), so ColorOS's 5-step
   enrollment ring advances instead of staying at 0 until completion.

## trustedvm firmware

The trustedvm firmware must match the `vm-system/system.img` rootfs verity root
hash.

- HOS 4 `OS4.0.2.0.XOLMIXM` firmware package:
  `fw_onyx_onyx_global-ota_full-OS4.0.2.0.XOLMIXM-user-17.0-64ff04aebd.zip`
  (MD5 `9cc32882323e1216db86c2bb04355c51`), `firmware-update/vm-bootsys.img`.
- `trustedvm.mdt` MD5 `faa960dea570e71fc99b50054220f9a5` plus
  `trustedvm.b00..b04`.
- `trustedvm.b03` MD5 `a566a1c7b286169a11543991bc496ab7` carries root hash
  `dcb13c...` and `b04` SHA-384 hashes match the firmware files.
- The older `vm-bootsys_a` firmware (`f5a515...` verity root) does not match
  HOS 4 `vm-system/system.img` (`dcb13c...`) and causes dm-verity/FEC loops.

The qvirt trustedvm autostart config points to
`/odm/firmware/vm-system/system.img` and persist disk
`/mnt/product/vm-persist/trustedvm/persist.img`. The patched
`vendor.qti.qvirt-service_rs` points `/system_ext/bin/qcrosvm` at
`/odm/vm-systems/qcrosvm` (same-length path) because `/system_ext` is EROFS on
this port.

## Flashing / deployment notes

1. Back up `/vendor` and `/odm`; both must be remounted `rw` only during copy
   and restored to `ro` afterwards. `vendor_dlkm` is handled separately.
2. Decompress the VM rootfs before boot:
   `gzip -dc odm/firmware/vm-system/system.img.gz > /odm/firmware/vm-system/system.img`
3. Copy `artifacts/odm/...`, `artifacts/vendor/...`, and (if desired)
   `artifacts/vendor_dlkm/...` preserving paths and the modes in the table
   above.
4. Apply the SELinux labels from `vendor_file_contexts` (for example
   `restorecon` on the new paths, or set them explicitly): `mifaced` ->
   `hal_allocator_default_exec`, `tee-supplicant` -> `tee_exec`, libraries,
   TAs and firmware -> `vendor_file`, manifests/configs/rc/policy -> the
   labels in `vendor_file_contexts`.
5. Ensure the SELinux policy is the Enforcing-compatible candidate above
   (`vendor_sepolicy.cil` md5
   `56eb6f1a7023725a7a2c83b2e03160ef`) and reboot.
6. Set `persist.sys.rmtool.selinux=enforcing` if using the RM Tool base; this
   repo's policy was verified with Android Enforcing enabled.

## Verified behavior

- `trustedvm` boots with the HOS 4 rootfs mounted, `TVMMink` announces QRTR
  service `5008` (`QTVM Mink Platform`, node 20), and `mifaced` runs in
  `hal_allocator_default`.
- `/dev/tee0` and `/dev/teepriv0` are labelled `tee_device`; `tee-supplicant`
  runs in `tee`; `mitee_dlkm` is loaded.
- Secure camera opens through MinkIPC/QRTR and the face TA loads.
- Face enrollment reaches `get a valid image handle result, finish enroll_end
  with success` (`BiometricScheduler success: true`), with the enrollment
  progress ring advancing through the 5 steps.
- Face unlock succeeds under SELinux Enforcing via
  `authenticateWithContext` (`get a valid image handle result, finish
  authenticate_end with success`; `AuthenticationClient onAuthenticated(true)`).
- No `hal_allocator_default`, `tee`, graphics-allocator or face-HAL denials
  with `permissive=0` during enrollment or unlock.

## Notes

- `/vendor`, `/odm` stay read-only at runtime.
- The HOS 4 `system.img` is stored gzip-compressed solely for GitHub's 100 MB
  per-file limit; the live path remains `/odm/firmware/vm-system/system.img`.
- `vendor_dlkm/lib/modules/*` is owned/handled separately by the device owner;
  live deployment writes only `/odm` and `/vendor`.
