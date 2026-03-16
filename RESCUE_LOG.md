# Debian Trixie GNOME Desktop Rescue Log

**Date:** 2026-03-15 / 2026-03-16
**System:** Debian 13 (Trixie)
**Kernel:** 6.12.74+deb13+1-amd64
**GNOME:** 48.7 / mutter 48.7
**GPU:** Intel UHD 770 (Raptor Lake-S, iGPU) + NVIDIA RTX 4060 Ti 16GB

---

## Problem

After uninstalling GNOME from within the GNOME Software Center and force-shutting down the system, the machine could no longer boot into a graphical desktop. GDM started but no login screen appeared.

---

## Root Cause Analysis

### Layer 1 — Wrong Xorg Driver

`/etc/X11/xorg.conf` forced the NVIDIA X driver (`Driver "nvidia"`), but:
- The monitor was physically connected to the **Intel iGPU** ports
- The NVIDIA KMS modules (`nvidia_drm`, `nvidia_modeset`, `nvidia_uvm`) were **blacklisted** in `/etc/modprobe.d/blacklist-nvidia.conf`
- Without `nvidia_drm`, NVIDIA had no DRM device (`/dev/dri/card1` did not exist)
- Xorg tried to initialize NVIDIA, failed with "Insufficient permissions", and crashed

### Layer 2 — Wrong GLX Alternative

The `glx` update-alternatives was set to `/usr/lib/nvidia` (priority 100), pointing all OpenGL/EGL libraries to NVIDIA. Since NVIDIA was not functional, any GL call failed.

### Layer 3 — NVIDIA EGL Taking Priority Over Mesa

`/usr/share/glvnd/egl_vendor.d/10_nvidia.json` loaded `libEGL_nvidia.so.0` before Mesa's `50_mesa.json`, causing EGL initialization to fail silently before Mesa could take over.

### Layer 4 — GDM Wayland Forcibly Disabled

`/etc/gdm3/daemon.conf` contained `WaylandEnable=false`. A udev rule (`/usr/lib/udev/rules.d/61-gdm.rules`) also wrote `WaylandEnable false` into `/run/gdm3/custom.conf` at runtime upon detecting the `nvidia` kernel module — which was loaded (even though its submodules were blacklisted).

### Layer 5 — CRITICAL: Invalid COGL_DRIVER Breaking gnome-shell

Three config files set `COGL_DRIVER=gl` system-wide:

| File | Content |
|------|---------|
| `/etc/environment.d/99-disable-gpu.conf` | `COGL_DRIVER=gl` |
| `/etc/gdm3/PreSession/default` | `export COGL_DRIVER=gl` |
| `/etc/profile.d/gdm-software-render.sh` | `export LIBGL_ALWAYS_SOFTWARE=1` + `GALLIUM_DRIVER=llvmpipe` |

**Why this was fatal:** In GNOME 48, mutter's cogl only accepts three driver names:
- `gl3`
- `gles2`
- `nop`

The old name `"gl"` was removed. When `COGL_DRIVER=gl` was set, `cogl-renderer.c:driver_name_to_id()` received an unrecognized string, triggered `g_warn_if_reached()`, returned `COGL_DRIVER_ID_ANY` (invalid), and gnome-shell immediately exited with code 1:

```
Failed to setup: Unable to initialize the Clutter backend: no available drivers found.
```

This caused **both** the GDM greeter session and the user desktop session to crash on every launch.

Additionally these files also set:
- `MESA_GL_VERSION_OVERRIDE=2.1` — capped OpenGL to version 2.1 (GNOME 48 requires 3.3+)
- `MESA_GLSL_VERSION_OVERRIDE=120` — capped GLSL version
- `LIBGL_ALWAYS_INDIRECT=1` — disabled direct rendering
- `GALLIUM_DRIVER=llvmpipe` — forced CPU software rendering

### Layer 6 — Stale Systemd User Session Environment

Even after the files were deleted, the `Debian-gdm` and `am` user systemd sessions had the bad variables cached in memory (imported at session start time). These had to be cleared explicitly.

---

## Fix Steps Applied

### Step 1 — Fix Xorg: Remove Forced NVIDIA Config

```bash
sudo mv /etc/X11/xorg.conf /etc/X11/xorg.conf.bak
```

Xorg now auto-detects and uses the `modesetting` driver with Glamor acceleration on Intel UHD 770 (Mesa/iris).

Confirmed in GDM Xorg log:
```
(II) modeset(0): glamor X acceleration enabled on Mesa Intel(R) Graphics (RPL-S)
```

### Step 2 — Fix GLX Alternative: Switch from NVIDIA to Mesa

```bash
sudo update-alternatives --set glx /usr/lib/mesa-diverted
```

### Step 3 — Disable NVIDIA EGL Priority

```bash
sudo mv /usr/share/glvnd/egl_vendor.d/10_nvidia.json \
        /usr/share/glvnd/egl_vendor.d/10_nvidia.json.disabled
```

### Step 4 — Enable Wayland in GDM

```bash
# /etc/gdm3/daemon.conf
# Changed: WaylandEnable=false  →  #WaylandEnable=false
```

### Step 5 — Reinstall GNOME/GDM Packages

```bash
sudo apt-get install --reinstall -y \
  gdm3 gnome-shell gnome-shell-common gnome-session \
  gnome-session-common gnome-settings-daemon \
  libmutter-16-0 mutter-common mutter-common-bin gir1.2-mutter-16
```

### Step 6 — Clear GDM User State

```bash
sudo rm -rf /var/lib/gdm3/.config/dconf /var/lib/gdm3/.local/share/gnome-shell
```

### Step 7 — CRITICAL FIX: Remove Bad COGL_DRIVER Config Files

```bash
sudo rm /etc/environment.d/99-disable-gpu.conf
sudo rm /etc/gdm3/PreSession/default
sudo rm /etc/profile.d/gdm-software-render.sh
```

### Step 8 — Clear Stale Systemd Session Environment

```bash
# Kill stale Debian-gdm session
sudo systemctl stop gdm
sudo pkill -u Debian-gdm -9
sudo systemctl start gdm

# Clear cached env from am user session
systemctl --user daemon-reexec
```

### Step 9 — Full GDM Restart

```bash
sudo systemctl stop gdm
sudo pkill -u Debian-gdm -9
sleep 2
sudo systemctl start gdm
```

---

## Final Working State

| Component | Status |
|-----------|--------|
| Xorg driver | `modesetting` (Intel iGPU, Glamor accelerated) |
| GLX | Mesa (`/usr/lib/mesa-diverted`) |
| EGL | Mesa only (NVIDIA EGL disabled) |
| GDM | Wayland mode, greeter working |
| gnome-shell greeter | Running as Wayland display server on `/dev/dri/card0` (i915) |
| User desktop | Fully accessible |
| COGL_DRIVER | Unset (mutter auto-selects `gl3`) |
| OpenGL | Hardware accelerated via Intel UHD 770 + Mesa iris |

Journal confirmation of working state:
```
gnome-shell: Obtained a high priority EGL context
gnome-shell: Using Wayland display name 'wayland-0'
gnome-shell: Created gbm renderer for '/dev/dri/card0'
gnome-shell: Boot VGA GPU /dev/dri/card0 selected as primary
gnome-shell: Registering session with GDM
```

---

## Files Changed / Removed

| File | Action |
|------|--------|
| `/etc/X11/xorg.conf` | Renamed to `.bak` |
| `/usr/share/glvnd/egl_vendor.d/10_nvidia.json` | Renamed to `.disabled` |
| `/etc/gdm3/daemon.conf` | Commented out `WaylandEnable=false` |
| `/etc/environment.d/99-disable-gpu.conf` | **Deleted** |
| `/etc/gdm3/PreSession/default` | **Deleted** |
| `/etc/profile.d/gdm-software-render.sh` | **Deleted** |
| `/var/lib/gdm3/.config/dconf` | Cleared |
| `/var/lib/gdm3/.local/share/gnome-shell` | Cleared |

---

## Packages Reinstalled

```
gdm3 gnome-shell gnome-shell-common gnome-core gnome-session
gnome-session-common gnome-settings-daemon
libmutter-16-0 mutter-common mutter-common-bin gir1.2-mutter-16
```

---

## Key Lesson

When upgrading to **GNOME 48**, the old `COGL_DRIVER=gl` environment variable is **fatal**.
The valid values for GNOME 48+ are: `gl3`, `gles2`, `nop`
Any script or config file setting `COGL_DRIVER=gl` must be removed or updated.
