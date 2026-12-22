# Grail OS

Grail OS is an experimental, low-overhead `x86_64` operating system built from scratch on a custom-configured Linux 6.12.5 kernel, a native Rust/Smithay Wayland compositor, and a compiled Slint desktop environment.

Designed to run entirely in volatile RAM (`initramfs`/`tmpfs`) with a strictly enforced dark-mode interface (`#0D0D0F`) and zero persistent background telemetry, the system targets resource-constrained hardware, legacy Intel laptops (tested on MacBook Pro 2013 Retina), and isolated workstation environments.

---

## Resource Footprint

Measured on physical `x86_64` hardware (8 GB RAM, Intel Core i5/i7, 1280x800 EFI framebuffer):

| Runtime State | Resident Memory (`free -h`) | Active Processes |
| :--- | :--- | :--- |
| Base system idle (Compositor + Shell) | `~47 MB` | `runit`, `udevd`, `gos-compositor`, `grail-os-ui` |
| Active session (Shell + Terminal + File Manager + Wi-Fi + Browser) | `~293 MB` | Above + `wpa_supplicant`, `gos-browser` (WebKitGTK) |
| ISO image size (UEFI GRUB + Kernel + Compressed `initramfs`) | `~284 MB` | Single-file bootable image |

---

## System Architecture

Grail OS eliminates traditional desktop distribution layers (`systemd`, `Xorg`, `D-Bus` session buses, `PulseAudio`/`PipeWire` daemons, and multi-gigabyte desktop environments) in favor of a flat, deterministic process tree.

```text
+-------------------------------------------------------------------------+

|                            USER SPACE (RAM)                             |
|                                                                         |
|  +-----------------------+  +-------------------+  +-----------------+  |
|  |     grail-os-ui       |  |    gos-browser    |  |  Client Apps    |  |
|  | (Rust + Slint Shell)  |  | (C + WebKit2GTK)  |  | (Wayland/GTK3)  |  |
|  +-----------+-----------+  +---------+---------+  +--------+--------+  |
|              |                        |                     |           |
|              +------------------------+---------------------+           |
|                                       | Wayland Protocol (wl_surface)   |
|  +------------------------------------v------------------------------+  |
|  |                          gos-compositor                           |  |
|  |            (Rust + Smithay, Software/DRM Renderer)                |  |
|  +------------------------------------+------------------------------+  |
|                                       | libinput / mmap(/dev/fb0)       |
+---------------------------------------v---------------------------------+

|                        LINUX KERNEL 6.12.5 (x86_64)                     |
|                                                                         |
|  [EFI_FB / SIMPLEDRM]   [libinput / i2c-hid]   [ALSA HDA]   [cfg80211]  |
+-------------------------------------------------------------------------+
```

### 1. Boot & Init Subsystem (`PID 1`)
* **Bootloader:** GRUB2 EFI (`x86_64-efi`) loading the bzImage kernel and a single `xz`-compressed `initramfs` archive directly into RAM.
* **Init System:** `runit` (`runit-init` as `PID 1`), executing a deterministic three-stage boot sequence (`/etc/runit/1`, `/etc/runit/2`, `/etc/runit/3`).
* **Volatile Memory Reclamation:** During stage 1 (`/etc/runit/1`), hardware modalias probing loads required kernel modules (`wl.ko`, `snd-hda-intel`, `i2c-hid`, `e1000`), initializes network interfaces, and immediately purges `/lib/modules` and `/lib/firmware` from `tmpfs` to reclaim ~60–90 MB of RAM prior to launching the graphical session.

### 2. Display Server (`gos-compositor`)
* **Implementation:** Custom Wayland compositor written in Rust using the `Smithay` toolkit.
* **Graphics Backend:** Direct rendering onto the kernel UEFI framebuffer (`/dev/fb0` via `SIMPLEDRM`/`EFI_FB`) using a double-buffered software compositor (`Pixman`/BGRX8888), avoiding proprietary GPU driver bloat while maintaining consistent frame delivery across legacy Intel/Apple hardware and virtualized environments (QEMU `OVMF`).
* **Window Management:** Implements `xdg-shell` (`xdg_toplevel`, `xdg_popup`), `wl_data_device` (clipboard/selection), `wl_seat` pointer/keyboard routing via `libinput`, window raising, and interactive move/resize grabs.

### 3. Desktop Environment (`grail-os-ui`)
* **Implementation:** Native Rust application with a declarative `Slint` UI compiled directly to machine code.
* **UI Palette:** Enforced dark-only surface hierarchy (`#0D0D0F` canvas, `#141418` elevated panels, `#2A2A32` borders, `#F5F5F7` primary typography, `#30D158` active status).
* **Integrated Subsystems:**
  * **Top Bar & Menus:** Application focus tracking, system power management (`sync()` + `LINUX_REBOOT_CMD_POWER_OFF` / `LINUX_REBOOT_CMD_RESTART`), live clock, and network status indicator.
  * **Control Center & Wi-Fi Manager:** Direct control socket communication with `wpa_supplicant` via `wpa_cli` (`nl80211`/`wext`), supporting hardware state detection, scan scheduling, WPA/WPA2 PSK authentication, and DHCP lease acquisition (`udhcpc`).
  * **Embedded Terminal:** Direct PTY/command execution interface without external terminal emulator dependencies.
  * **File Manager:** Directory traversal, file inspection, and on-demand metadata stripping.
  * **Dock:** Auto-hiding application launcher with hover magnification and single-click emergency lockdown trigger.

### 4. Web Browser (`gos-browser`)
* **Implementation:** Native C wrapper around `GTK3` (`GDK_BACKEND=wayland`) and `WebKit2GTK 4.1`, backed by `GStreamer` (`gst-libav`, `gst-plugins-good/bad`, `gst-alsa`) for HTML5 H.264/AAC media playback and WebRTC.
* **Ephemeral Execution:** Initialized with `webkit_web_context_new_ephemeral()`, keeping cookies, local storage, cache, and session state strictly in RAM.
* **Privacy & Fingerprint Hardening:**
  * Content blocking via `WebKitUserContentFilter` targeting third-party analytics and ad-network scripts (`script`, `ping`, `raw`) while preserving first-party media CDNs.
  * Document-start JavaScript injection (`WebKitUserScript`) providing no-op stubs for common tracking globals (`ym`, `ga`, `gtag`, `fbq`) to prevent broken page layouts.
  * Canvas readout perturbation (`toDataURL`), normalized WebGL vendor/renderer strings, and standardized Linux `User-Agent` headers.

### 5. Security & Zero-Leak Controls (`Perimeter`)
* **Full-Screen Lockdown Overlay:** Immediate input-grabbing lock screen triggered from the Top Bar or Dock, blocking access to underlying Wayland surfaces until authenticated.
* **Network Privacy Controls:** MAC address randomization on wireless interfaces and instant network kill-switch.
* **Metadata Sanitization:** Built-in stripping of EXIF/XMP/document metadata prior to external file transfer, leaving source files on local storage unmodified.

---

## Repository Layout

```text
grail-os/
├── gos-compositor/             # Rust/Smithay Wayland compositor
├── grail-os-ui/                # Rust/Slint desktop shell, TopBar, Dock, Wi-Fi & File Manager
├── gos-browser/                # C/GTK3/WebKit2GTK ephemeral browser + CSS theme
├── system/
│   ├── etc/runit/1             # Stage 1 init script (hardware probing, module cleanup, network)
│   └── build.sh                # initramfs cpio/xz packing & GRUB2 UEFI ISO builder
└── kernel-6.12.5-wayland.config # Minimal Linux 6.12.5 x86_64 kernel configuration
```

---

## Hardware & Virtualization Support

* **Architecture:** `x86_64` (UEFI GOP boot required).
* **Tested Hardware:** Apple MacBook Pro 11,1 (Late 2013 Retina) — Broadcom BCM4360 (`wl.ko`), Intel HDA (`snd_hda_intel`), Apple SPI/USB trackpad (`bcm5974`), and Intel Haswell UEFI framebuffer.
* **Virtualization:** QEMU (`-cpu max -bios OVMF.fd -vga std -device e1000 -device intel-hda`).

---

## Deployment (Live USB)

1. Download `grail-os.iso` from the [Releases](https://github.com) page.
2. Write the image to a USB flash drive in raw block mode:
   * **Linux / macOS:**
     ```bash
     sudo dd if=grail-os.iso of=/dev/sdX bs=4M status=progress oflag=sync
     ```
   * **Windows:** Use Rufus and select **DD Image mode** when prompted.
3. Boot the target machine in **UEFI mode** (on Intel Macs, hold `Option` during power-on and select `EFI Boot`).
