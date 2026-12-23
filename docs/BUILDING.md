# Building RETROX OS

## Requirements

Recommended build host: Debian 13 amd64 or the GitHub Actions Ubuntu runner defined in the workflow.

Packages:
- live-build
- debootstrap
- squashfs-tools
- xorriso
- ca-certificates

## Local build

From the repository root:

```bash
sudo apt update
sudo apt install -y live-build debootstrap squashfs-tools xorriso ca-certificates
lb config
sudo lb build
```

If the build configuration changes substantially, clean old build state before rebuilding:

```bash
sudo lb clean --purge
lb config
sudo lb build
```

Do not run `lb clean --purge` if you need to preserve intermediate build artifacts.

## GitHub Actions build

1. Create repository `rethertack/RETROX-OS`.
2. Upload and commit this scaffold.
3. Open the Actions tab.
4. Run **Build RETROX OS ISO** or push to `main`.
5. Download the generated `retroX-os-iso` artifact from the workflow run.

The workflow stores the ISO as an artifact, not in Git history.

## ISO size limit

The workflow checks the produced ISO against 2 GiB. A build over the limit fails with a clear error. Reduce optional packages or move large applications to post-install downloads; do not remove boot-critical packages silently.

## Validation

Test the ISO in a virtual machine before writing it to USB. When testing on real hardware, back up important data first. Writing an ISO to a USB drive erases that USB drive.
