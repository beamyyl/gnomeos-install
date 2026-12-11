# MADE WITH AI!!!!!!!!!!!!
(GPT-6.2 Sol)

# GNOME OS installer for Arch ISO

Boot the stock Arch ISO in x86-64 UEFI mode and run `./gnomeos-install`. You can create the GNOME OS partitions in unallocated space or supply your own mounts. The installer downloads [GNOME OS Nightly](https://os.gnome.org/docs/ci-outputs.html) and follows the [GNOME OS dual-boot layout](https://os.gnome.org/docs/manual-dual-boot.html).

## Install into unallocated space

Choose **Create GNOME OS partitions in unallocated space** and select an existing EFI System Partition on the target disk. The installer uses the largest contiguous, MiB-aligned free range. It reserves two 4 GiB `/usr` slots and two 275 MiB verity slots, then gives the rest to a new Btrfs root. The partition layout needs at least 9,766 MiB of contiguous free space, including 1 GiB for root. If the new root is too small to hold the temporary download, use `--download-dir` to stage it elsewhere. Existing partitions stay in place, and the installer reuses the selected EFI partition without formatting it. If the disk already has an XBOOTLDR partition, the installer also reuses it.

To preview the automatic layout with a specific EFI device:

```sh
./gnomeos-install --auto --efi-device /dev/nvme0n1p1 --plan
```

In the install flow, type `CREATE` to allocate the five partitions, format the new root, and mount it with the selected EFI partition. Then type `INSTALL` when prompted. If you stop after creating the partitions, run the same automatic mode again and select the same EFI partition. Type `REUSE` to continue with the existing layout. The same confirmation words work in upper or lower case.

## Prepare partitions manually

Use your preferred partition editor. The root, EFI System Partition (ESP), update slots, and optional XBOOTLDR must be on the same GPT disk. You choose their positions and live mount paths. Secure Boot must be disabled for this installer.

| Role | GPT type name in `sgdisk` | `sgdisk` code | Preparation |
| --- | --- | --- | --- |
| Root | Linux filesystem or Linux x86-64 root (/) | `8300` or `8304` | Empty ext4 or single-device Btrfs with its top level as the default. Mount it read-write. |
| ESP | EFI system partition | `ef00` | Mount the existing FAT partition read-write. |
| Optional XBOOTLDR | Extended boot loader partition | `ea00` | Mount a FAT partition read-write if the shared ESP is small. |
| Two `/usr` slots | Linux x86-64 /usr | `8314` | At least 4 GiB each. Leave both unformatted and unmounted. |
| Two verity slots | Linux x86-64 /usr verity | `8319` | At least 275 MiB each. Leave both unformatted and unmounted. |

Leave the four update slot labels blank on a fresh install. The installer uses partition order for slot A and slot B by default. Override individual choices with `--usr-a`, `--verity-a`, `--usr-b`, and `--verity-b`. At install time, the installer marks the selected root as type `8304` so GNOME OS can discover it at boot. This changes only the partition type. If the disk already has another partition with that type, the installer reports the conflicting device.

Mount optional data filesystems such as `/home` under the target root. The installer generates `/etc/fstab` from the mounts. The ESP can be mounted inside or outside the target. For the installed system it uses `/efi`, `/boot/efi`, or `/boot`, mapping an arbitrary live ESP location to `/efi`. A mounted XBOOTLDR becomes `/boot`. Allow space for the current and next kernel on the partition that will hold them. Plain ext4 and top-level Btrfs roots are supported. Encrypted roots and Btrfs root subvolumes need their own early boot configuration.

Btrfs supports the no-copy-on-write attribute used by GNOME OS Nightly's default swap file. With an ext4 root, the default swap setup may fail and cause a boot delay. A dedicated swap partition is optional.

## Run from Arch ISO

If any installer dependencies are missing from your Arch ISO, install them in the live environment.

```sh
pacman -S --needed python binutils btrfs-progs cryptsetup curl efibootmgr gptfdisk
```

To start the manual flow after mounting your partitions:

```sh
./gnomeos-install
```

Choose **Use partitions you already mounted**, then enter your root mount path or accept `/mnt`. The installer detects the mounted EFI and XBOOTLDR partitions on that disk. Review the summary, confirm the download, and type `INSTALL` after image verification. The installer seeds slot A, records the filesystem mounts, and adds a GNOME OS entry to the UEFI boot order. After installation, unmount your filesystems and select **GNOME OS** from the firmware boot menu.

Use `--plan` to check the mount layout without downloading anything. The download needs several gigabytes of temporary space on the target root. Use `--download-dir /path/to/mounted/storage` to put it on another filesystem, or `--iso /path/to/gnome_os_x86_64.iso` to install from an existing copy offline. The installer removes its temporary download on exit.

If installation is interrupted after it starts writing, retry with the same GNOME OS build and mount layout. GNOME OS dual boot is experimental upstream. Try the layout on a disposable disk or in a VM before relying on it.
