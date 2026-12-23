# RETROX OS — Architecture

## Base layer

- Debian 13 Trixie amd64
- Debian Live Build
- systemd
- XFCE for the initial desktop and safe fallback
- APT as the host package manager

## Planned system components

```text
RETROX OS
├── Boot and recovery
│   ├── Debian Live / installed boot
│   └── Recovery session
├── Session layer
│   ├── Gaming Mode (planned)
│   ├── Desktop Mode (XFCE)
│   └── Recovery Mode
├── RETROX applications (planned)
│   ├── Gaming UI / Launcher
│   ├── Mode Manager
│   ├── Universal Software Center
│   ├── Installer Manager
│   └── Game Registry
├── Gaming compatibility (optional downloads)
│   ├── Steam / Proton
│   ├── Wine
│   ├── Lutris / Heroic
│   ├── DXVK / VKD3D-Proton
│   └── GameMode / MangoHud
└── Debian host
    ├── APT / DEB
    ├── Flatpak / AppImage
    └── Podman / Distrobox isolation
```

## Key design rules

1. Keep the host Debian-compatible.
2. Do not install Arch or RPM packages directly into the host filesystem.
3. Large game runtimes must be optional downloads.
4. Gaming UI must never be the only way to reach the desktop or recovery tools.
5. Every custom service needs a documented purpose, resource cost and disable/recovery path.
6. Prefer supported Debian packages; pinning random third-party repositories is a security and maintenance risk.

## Graphics strategy

Use the open-source graphics stack as the safe baseline. Proprietary NVIDIA support is an optional hardware-specific path and must be validated against the exact GPU PCI ID, kernel, Xorg/Wayland session and available driver branch. Always retain a bootable fallback.

## Data safety

The installer must identify disks clearly and require a separate confirmation before formatting or repartitioning. External game drives should be mounted without destructive changes.
