# RETROX OS

**A gaming-first Debian-based Linux distribution by Rethertack.**

RETROX OS is planned as a lightweight, controller-friendly Linux gaming environment with a familiar desktop fallback. The first milestone is a bootable Debian 13 (Trixie) amd64 live ISO. Gaming launchers and large compatibility runtimes are installed after the base OS is working.

> Project status: **Planning + Phase 1 scaffold**. This repository scaffold is not yet a tested or released operating system.

## Goals

- Gaming Mode as the default experience in a later milestone.
- XFCE Desktop Mode for normal computer use.
- Recovery Mode for troubleshooting.
- Debian packages first; Flatpak/AppImage and Windows compatibility layers added in later phases.
- Cloud ISO builds through GitHub Actions.
- Target ISO size: 2 GB maximum. This is a build constraint, not a promise that the installed system or all games fit within 2 GB.

## Initial build

The initial ISO is intentionally conservative: Debian live boot, XFCE, network tools and basic utilities. It does **not** yet include Steam, Proton, Wine, Lutris, Heroic, NVIDIA proprietary drivers or the custom RETROX launcher.

### Build locally (Debian 13 recommended)

Install prerequisites:

```bash
sudo apt update
sudo apt install -y live-build debootstrap squashfs-tools xorriso
```

From the repository root:

```bash
lb config
sudo lb build
```

The resulting ISO is normally created in the repository root. See `docs/BUILDING.md` for details.

## GitHub Actions

Push this repository to `rethertack/RETROX-OS`. The workflow in `.github/workflows/build-iso.yml` builds the ISO in GitHub's cloud runner and uploads it as an Actions artifact. It does not commit the ISO into Git.

## Project principles

1. Boot reliably before adding gaming complexity.
2. Keep the base image small; install large runtimes on demand.
3. Never remove critical system services just to chase a RAM target.
4. Never format or repartition user storage without explicit consent.
5. Treat NVIDIA 920MX support as a hardware-validation task, not a guaranteed feature.
6. Do not claim universal Windows game or anti-cheat compatibility.

## Roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/HARDWARE.md](docs/HARDWARE.md).
