# RETROX OS — Project Plan

## 1. Product definition

RETROX OS is a Debian 13 Trixie-based, gaming-first desktop distribution. It should boot on ordinary x86-64 PCs, provide a simple gaming-focused interface, and retain a conventional desktop for productivity and troubleshooting.

### Product modes

- **Gaming Mode (planned default):** controller-first game library and launcher.
- **Desktop Mode:** XFCE session for browser, documents, file management and general use.
- **Recovery Mode:** safe troubleshooting session with conservative graphics and repair tools.

### Supported input

- Game controllers where supported by Linux kernel/input drivers.
- Keyboard and mouse at all times.
- Touch support is not a first-release requirement.

## 2. Target user and hardware

Initial validation target: ASUS X541UV-class laptop, Intel integrated graphics, optional NVIDIA GeForce 920MX, 4 GB RAM and SSD. The first release must also remain usable on systems without NVIDIA hardware.

The hardware profile is a test target, not a minimum-hardware guarantee. Actual PCI IDs, firmware, graphics driver and display output must be tested.

## 3. Installation and software strategy

| Software type | Planned handling |
|---|---|
| Debian DEB/APT | Native, preferred |
| Flatpak | Optional, user-installed |
| AppImage | Supported with required FUSE/runtime dependencies |
| Portable archives | Supported where safe |
| Windows EXE/MSI | Wine/Proton compatibility, not guaranteed |
| RPM | Isolated container via Distrobox/Podman |
| Arch packages | Isolated container; never mix Arch packages into the Debian host |
| Nix | Optional evaluation |
| Snap | Optional evaluation, not part of minimal base |
| Source builds | Developer workflow, not a default user install path |

Do not promise that every package format runs natively on the Debian host. RPM/Arch packages must be isolated to avoid dependency conflicts.

## 4. Gaming stack (later phases)

- Steam + Proton
- Wine
- Lutris
- Heroic Games Launcher
- DXVK for DirectX 9/10/11 translation where supported
- VKD3D-Proton for DirectX 12 translation where supported
- GameMode
- MangoHud as optional overlay

Windows games can fail due to anti-cheat, DRM, launchers, codecs, GPU feature limits or publisher restrictions.

## 5. Release size and storage

- Initial ISO target: at most 2 GB.
- The ISO is only the installer/live environment. It does not include every game, Steam runtime, Proton version, LibreOffice component or container image.
- Large components are downloaded after installation.
- If the ISO exceeds the limit, CI must fail and report the size. It must not silently delete essential packages.
- Initial filesystem target: ext4.
- External storage support should include NTFS, exFAT and FAT32 where packages are available.
- Never format, repartition or erase user drives without explicit confirmation.

## 6. Performance principles

- Enable zram in a later performance milestone after testing.
- Consider SSD swap as an installer/user choice.
- Use GameMode only when requested by a game or user.
- Avoid aggressive service-killing scripts.
- Measure boot time, idle RAM, game frame pacing and thermals on real hardware.
- Any RAM figures are goals to measure, not promises.

## 7. Development milestones

### Phase 0 — Planning and repository foundation
- Product scope and architecture
- Build documentation
- GitHub Actions workflow
- Package list and ISO size guard

### Phase 1 — Bootable Debian foundation
- Build Debian 13 amd64 live ISO
- Boot in a VM
- Test keyboard, mouse, networking, audio and XFCE
- Verify ISO checksum and size

### Phase 2 — Session and mode manager
- Create RETROX session selector
- Gaming/Desktop/Recovery mode entry points
- Safe fallback to XFCE

### Phase 3 — Gaming UI and game library
- Controller-first launcher
- Game registry and import/detection
- Keyboard/mouse navigation

### Phase 4 — Compatibility layer
- Steam/Proton, Wine, Lutris, Heroic
- DXVK/VKD3D-Proton capability checks
- Per-game compatibility notes

### Phase 5 — Universal Software Center
- APT integration
- Flatpak and AppImage handling
- Safe isolated Distrobox workflows for RPM/Arch
- Clear warnings and rollback/error reporting

### Phase 6 — Installer and recovery
- Guided installer
- Explicit disk selection and destructive-action confirmation
- Recovery tools and safe graphics mode

### Phase 7 — Performance and release
- zram/swap tuning
- Hardware test matrix
- Accessibility and localization
- Signed checksums, release notes and reproducible build improvements

## 8. Definition of done for Phase 1

- CI completes successfully.
- ISO is no larger than 2 GB.
- ISO boots in a virtual machine.
- XFCE desktop loads.
- Keyboard, mouse and network work.
- No user disk is automatically formatted.
- Build instructions are reproducible and documented.
