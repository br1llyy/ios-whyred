# whyred — Android kernel 6.12 port status

Target: Xiaomi Redmi Note 5 Pro (whyred, SDM636/PM660), ArrowOS 13 userspace,
kernel `6.12.53-g9fd874ef5716-dirty` from the `kgsl-6.12` branch of
`kernel_common`.

## Where we are

| Item | State |
| --- | --- |
| Kernel builds (full vendor defconfig, `-j6`) | OK |
| QEMU strict pre-flight (46 checks, stages 0-4) | OK for every image |
| Display (mdp5 DRM, TI TD4310 DSI panel) | OK, atomic commits + vblank every frame |
| KGSL GPU | OK (`QCOM_KGSL=y`, Adreno 509) |
| HWC (CAF `libsdedrm.so`) | OK since exp150 — `present failed` = 0 |
| ION shim (`/dev/ion`) | OK |
| QSEECom shim (`/dev/qseecom`) | OK, `qsee_version=0x1001000` |
| keymaster1 / keystore2 | OK |
| adb authorized + root | OK |
| `sys.boot_completed=1` | **OK** — exp159, `boot=[1]` at t=110 s |
| Bootloader boot-image size limit | **found**: the bootloader refuses a boot image above roughly 20.7 MB |

The boot that reached `sys.boot_completed=1`:

```
kernel: 6.12.53-g426471e25452-dirty
image:  boot-6.12-exp159-drmlog.img (19 910 656 bytes)
QEMU strict pre-flight: 45/45 PASS
boot:   boot=[1] at t=110s, bootanim stopped,
        netd / zygote / system_server all stable
devices present: /dev/kgsl-3d0, /dev/snd, /dev/qseecom, /dev/spidev7.1
```

Everything is pushed to `main` of
`https://github.com/N1709/android_kernel_xiaomi_sdm660-6.12.git`
(`b47929c7f`).

## The kernel we ended up with

The tree is **upstream Linux 6.12 with the Qualcomm CAF drivers ported in**,
built **monolithic / static** (everything the userspace needs is `=y`,
because ArrowOS ships no `/system/lib/modules`).

| Part | Origin |
| --- | --- |
| Base kernel | upstream Linux 6.12 (LTS) |
| `drivers/gpu/msm/` (Adreno A6xx, KGSL) | CAF |
| `drivers/gpu/drm/msm/disp/` (MDSS5, DSI panel) | CAF |
| `drivers/misc/fastrpc.c`, QSEECom, ION shim | CAF |
| `drivers/input/touchscreen/synaptics_dsx/` | CAF (ported, still WIP) |
| `kernel/bpf/syscall.c` permission model | patched by us |
| `drivers/misc/whyred_bootwd.c` boot watchdog | written by us |

That mix is deliberate: the vendor HALs in `/vendor` are all CAF (Xiaomi /
MediaTek / Qualcomm), and a CAF HAL needs a CAF kernel to talk to.  The
upstream whyred tree in `user-why-red/android_kernel_xiaomi_sdm660_73`
(mainline 7.3) uses the same approach and confirmed the SPI work below.

## The two blockers we hit, and what they were

### 1. `netd` crash → zygote restart loop (exp150)

`netd` died with `exited with status 1` every five seconds, and
`/system/etc/init/netd.rc` has `onrestart restart zygote`, so init restarted
the zygote forever.  The boot never reached `sys.boot_completed=1`.

The userspace errors were:

```
E TetherController: Failed to open /proc/sys/net/ipv6/conf/all/forwarding:
    No such file or directory
E InterfaceController: Can't list /proc/sys/net/ipv6/conf: No such file or directory
E IptablesRestoreController: ip6tables-restore v1.8.7 (legacy):
    ip6tables-restore: unable to initialize table 'filter'
    (same for 'raw', 'mangle' and 'nat')
```

The GKI defconfig builds IPv6 and the whole netfilter stack as **modules**.
ArrowOS ships no `/system/lib/modules`, so a module can never be loaded.
The fix is to build the netfilter tables netd needs into the kernel.

### 2. The bootloader boot-image size limit (exp151 - exp153)

exp151 built in the whole netfilter stack and produced a 21.14 MB boot
image.  It no longer booted:

```
fastboot boot boot-6.12-exp151-drmlog.img
Sending 'boot.img' (20644 KB)   OKAY
Booting                         OKAY      <- but the phone goes straight
                                          <- back to fastboot, adb never
                                             appears
```

exp152 (minimal netfilter, 20.98 MB) failed the same way, while exp150
(20.67 MB) booted fine.  The decisive test was a padded image: the **known
good exp150 kernel**, byte for byte, with only the ramdisk enlarged to
21.27 MB — that booted.  So the limit is on the image size, not on the
kernel, and the whyred bootloader refuses a boot image above roughly
20.7 MB.

exp153 therefore drops the built-in drivers ArrowOS can never use on this
hardware (non-Qualcomm ethernet drivers, the ACPI stack, PCI, the unused
qdisc/classifier modules) and keeps the netfilter tables netd needs built
in.  The image has to end up below 20.67 MB.

exp153 boots (19.47 MB) and got `netd` further than ever before, but it
still died.  The remaining userspace errors were:

```
E IptablesRestoreController: iptables-restore v1.8.7 (legacy): unknown option "--clamp-mss-to-pmtu"
E IptablesRestoreController: iptables-restore v1.8.7 (legacy): unknown option "--or-mark"
E IptablesRestoreController: iptables-restore v1.8.7 (legacy): Couldn't find match `bpf'
E netd: Failed to initialize BandwidthController (Operation not permitted)
```

The xtables matches/targets netd restores (`TCPMSS`, `MARK`, `BPF`,
`CONNMARK`, `STATE`, `U32`, `POLICY`, `NFLOG`, …) and the traffic-control
stack its bandwidth controller needs (`NET_SCH_*`, `NET_CLS_*`, `NET_ACT_*`)
were all still `=m`, i.e. never loaded.

### 3. netd and the BPF permission model (exp154 - exp155)

With the xtables and tc support built in (exp154) netd starts, runs for a
few seconds and then dies with

```
E netd: Failed to initialize BandwidthController (Operation not permitted)
```

The reason is a kernel/userspace contract that changed in 5.9:

* Android's `netd` runs with the capability set
  `CHOWN DAC_OVERRIDE DAC_READ_SEARCH FOWNER IPC_LOCK KILL NET_ADMIN
  NET_BIND_SERVICE NET_RAW SETUID SETGID` — it has `CAP_NET_ADMIN` but
  **neither `CAP_BPF` nor `CAP_SYS_ADMIN`**.
* The CAF 4.4 kernel only required `CAP_NET_ADMIN` to load a
  `BPF_PROG_TYPE_SCHED_CLS` program (see `net/sched/cls_bpf.c`), which is
  what netd's traffic controller is built from.
* Upstream 5.9 added a blanket rule in `kernel/bpf/syscall.c`:

  ```c
  if (type != BPF_PROG_TYPE_SOCKET_FILTER &&
      type != BPF_PROG_TYPE_CGROUP_SKB &&
      !bpf_cap)
          goto put_token;          /* err = -EPERM */
  ```

  so every program type now needs `CAP_BPF`, and netd's `bpf()` calls come
  back `EPERM`.

`kernel/bpf/syscall.c` is patched to restore the pre-5.9 behaviour for the
program types that are guarded by `CAP_NET_ADMIN` anyway
(`is_net_admin_prog_type()`), and to let `CAP_NET_ADMIN` create the map
types that used to be unprivileged.  `CONFIG_NET_CLS_BPF`,
`CONFIG_NET_ACT_BPF` and `CONFIG_NET_CLS_MATCHALL` are built in as well,
and `CONFIG_NETFILTER_XT_MATCH_POLICY` needs `CONFIG_XFRM_USER` because the
`policy` match depends on `XFRM`.

### 4. The ConsumerIR HAL (exp156 - exp158)

With netd fixed, `system_server` got much further but then blocked
forever in

```
com.android.server.ConsumerIrService.getHidlHalService
    at com.android.server.SystemServer.startOtherServices
```

The service `android.hardware.ir@1.0` never registered, so
`finishBooting()` was never reached.  The vendor HAL
`/vendor/bin/hw/android.hardware.ir@1.0-service.xiaomi_sdm660` loads
`/vendor/lib64/hw/consumerir.spi.sdm660.so`, which opens **`/dev/spidev7.1`**.

That node did not exist here:

* `sdm630.dtsi` had **no SPI controller at all** (only I2C and UART), so the
  BLSP2 QUP3 controller had to be described.  The node was copied from the
  vendor device tree: `qcom,spi-qup-v2.2.1`, clock
  `GCC_BLSP2_QUP3_SPI_APPS_CLK`, DMA 8/9, IRQ 103, pinctrl on gpio24-27
  with function `blsp_spi7`.
* The CAF 4.4 `drivers/spi/spidev.c` had an extra `of_device_id` entry for
  `"qcom,spi-msm-codec-slave"` that upstream dropped, so the driver never
  bound to the vendor's IR node either.
* The **bus number comes from the `spi` DT alias**
  (`of_alias_get_id()` in `drivers/spi/spi.c`).  Without the alias the
  controller got a dynamic number and the node showed up as
  `/dev/spidev0.1`; the upstream whyred tree
  (`user-why-red/android_kernel_xiaomi_sdm660_73`) does the same thing with
  `aliases { spi7 = &blsp_spi7; }`.

### 5. netd's global-alert quota (exp159)

`system_server` then died in

```
Caused by: android.os.ServiceSpecificException: Remote I/O error (code 121)
    at INetd$Stub$Proxy.bandwidthSetGlobalAlert(INetd.java:2591)
    at NetworkStatsService.registerGlobalAlert(NetworkStatsService.java:1284)
```

`Remote I/O error (121)` is `ECONNRESET`: netd had died.  AOSP netd 13
installs the global data-saver alert with

```c
#define ALERT_IPT_TEMPLATE "%s %s -m quota2 ! --quota %" PRId64" --name %s\n"
```

(`platform/system/netd/server/BandwidthController.cpp`), and
`CONFIG_NETFILTER_XT_MATCH_QUOTA2` was not set.  iptables could not find
the `quota2` match, the restore failed, and netd killed itself with
SIGKILL — init then restarted netd, and every `system_server` restart hit
the same dead end.

Building `CONFIG_NETFILTER_XT_MATCH_QUOTA2` fixed it.
`CONFIG_NETFILTER_XT_MATCH_QUOTA2_LOG` is deliberately left off: it is the
piece that needs `NETLINK_NFLOG`, and without it netd only logs

```
W Netd: Unable to open qlog quota socket, check if xt_quota2 can send via UeventHandler
```

which is harmless — the stock 4.4 kernel has no `NETLINK_NFLOG` either.

## Error census (exp153, compared against the stock 4.4 kernel)

The stock ArrowOS kernel has **none** of these errors, so every one of them
is a 6.12 configuration gap rather than a ROM problem:

| Error | Count | Cause |
| --- | --- | --- |
| `adsprpcd: Device node open failed for domain 0` | 2096 | `CONFIG_QCOM_FASTRPC=m`; the vendor HAL wants `/dev/adsprpc-smd` |
| `IptablesRestoreController` (bpf/clamp-mss/or-mark/…) | 746 | xtables matches/targets were `=m` |
| `wificond: Failed to get NL80211 family info` | 165 | no Qualcomm WLAN driver in this tree |
| `QMI_FW control socket creation failed - 97` | 146 | no `rmnet_ctl` (vendor rmnet core is not in the tree) |
| `libmdmdetect: Failed to open SSR root dir` | 50 | no subsystem-restart driver |
| `MSM-irqbalance: Cannot find matching virq` | 49 | vendor irq topology |
| `Dpps: Failed to open msm_fb_panel_info` | 30 | no fbdev node (DRM-only display) |
| `Diag_Lib: Failed to open handle to diag driver` | 22 | no `/dev/diag` (vendor diag driver) |
| `netd: Failed to initialize BandwidthController` | 7 | BPF permission model (§3) |

Everything the phone needs at runtime has to be `=y`: ArrowOS ships no
`/system/lib/modules`, so a module is simply a missing feature.


## Configuration rules for this tree

* ArrowOS has no `/system/lib/modules`, so **anything the userspace needs at
  runtime must be built in** (`=y`), never a module.
* Keep `QCOM_KGSL=y` and `DRM_MSM=y`; `DRM_MSM_GPU` (the upstream Adreno
  driver) stays off — the display path is DRM display-only.
* Keep the CAF display-fence contract in `drivers/gpu/drm/msm/msm_display_fence.c`:
  the vendor HWC expects the `output_fence` / `output_fence_offset` CRTC
  properties, the `RETIRE_FENCE` connector property and the `input_fence`
  plane property.  Without them every frame fails with
  `HWC_ERROR_NO_RESOURCES`.
* Only the ramdisk and the kernel are changed; ArrowOS `/system` and
  `/vendor` are left alone.

## Build and test flow

```sh
# build (on the laptop)
ssh laptop 'cd ~/kernel_common && \
  make O=/home/n1709/build-kgsl ARCH=arm64 \
  CROSS_COMPILE=aarch64-linux-gnu- Image.gz dtbs -j6'

# repack a boot image
ssh laptop 'cd /home/n1709/whyred-flash && bash repack-expNNN.sh'

# mandatory pre-flight: 46/46 before every phone test
ssh laptop '/tmp/qemu-strict.sh /home/n1709/whyred-flash/boot-6.12-expNNN-drmlog.img'

# boot
ssh laptop 'fastboot boot /home/n1709/whyred-flash/boot-6.12-expNNN-drmlog.img'
```

The whyred bootloader only accepts `fastboot boot` from a **cold** fastboot
(phone off, VolDown+Power).  A warm fastboot (`adb reboot bootloader`)
accepts the command but silently drops straight back to fastboot.

Never flash `boot`, `modem`, `persist` or `recovery`.
