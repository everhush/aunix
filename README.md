# Aunix: Experimental multi-distribution Linux installer

Aunix is a shell-script experiment for installing and managing Linux distribution root filesystems on preselected partitions. It explores a common installation workflow for different distributions, using chroot, Btrfs subvolumes and GRUB boot configuration.

## Intended use

- Experiment with Linux distribution installation from an existing Linux environment.
- Explore multi-boot layouts using a shared boot partition and separate Btrfs subvolumes.
- Study distribution-specific package installation and bootloader configuration.

The script contains installation logic for Arch Linux, Alpine Linux, Artix, Gentoo, Funtoo, GNU Guix, NixOS and Void Linux (including musl). These are historical implementation targets, not verified compatibility claims.

## Status and precautions

This is an experimental installer, not a maintained or validated installation guide. Review [the installer script](i.sh) before considering any use. It modifies bootloader configuration, mounts filesystems, writes system files and downloads external code and packages. It also contains insecure or outdated installation behavior, including temporarily disabling package signature verification and setting an empty root password.

Do not run it on a machine or disk containing important data. The repository does not include all referenced assets or current installation validation. Use an isolated, disposable virtual machine for source analysis or testing. For normal Linux installations, prefer the distribution's supported installer.

## License

The installer declares GPL-3.0-or-later. See [LICENSES](LICENSES/).
