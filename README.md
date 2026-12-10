# GNOME OS installer for Arch ISO

Boot the stock Arch ISO in x86-64 UEFI mode, mount the filesystems you want to use, and run `gnomeos-install`. The installer uses a local [GNOME OS ISO](https://os.gnome.org/docs/ci-outputs.html) and follows GNOME OS's [manual dual-boot layout](https://os.gnome.org/docs/manual-dual-boot.html).

## Prepare the target

Use your preferred partition editor. The root, EFI System Partition (ESP), update slots, and optional XBOOTLDR must be on the same GPT disk. You choose their positions and live mount paths. Secure Boot must be disabled for this installer.

| Role | GPT type name in `sgdisk` | `sgdisk` code | Preparation |
| --- | --- | --- | --- |
| Root | Linux x86-64 root (/) | `8304` | Empty ext4 or single-device Btrfs with its top level as the default. Mount it read-write. |
| ESP | EFI system partition | `ef00` | Mount the existing FAT partition read-write. |
| Optional XBOOTLDR | Extended boot loader partition | `ea00` | Mount a FAT partition read-write if the shared ESP is small. |
| Two `/usr` slots | Linux x86-64 /usr | Use GUID `8484680c-9521-48c6-9c11-b0720656f69e` | At least 4 GiB each. Leave both unformatted and unmounted. |
| Two verity slots | Linux x86-64 /usr verity | Use GUID `77ff5f63-e7b6-4633-acf4-1565b864c0e6` | At least 275 MiB each. Leave both unformatted and unmounted. |

Leave the four update slot labels blank on a fresh install. The installer uses partition order for slot A and slot B by default. Override individual choices with `--usr-a`, `--verity-a`, `--usr-b`, and `--verity-b`. The adapter uses GPT autodiscovery for root, so only one partition on the target disk may have the x86-64 root type.

Mount optional data filesystems such as `/home` under the target root. The installer generates `/etc/fstab` from the mounts. The ESP can be mounted inside or outside the target. For the installed system it uses `/efi`, `/boot/efi`, or `/boot`, mapping an arbitrary live ESP location to `/efi`. If you supply `--xbootldr`, it becomes `/boot`. Allow space for the current and next kernel on the partition that will hold them. Plain ext4 and top-level Btrfs roots are supported. Encrypted roots and Btrfs root subvolumes need their own early boot configuration.

## Run from Arch ISO

If any installer dependencies are missing from your Arch ISO, install them in the live environment.

```sh
pacman -S --needed python binutils btrfs-progs cryptsetup efibootmgr gptfdisk
```

With the repository and GNOME OS ISO available to the live system, preview your layout. In this example the root is mounted at `/mnt/gnomeos` and the ESP at `/mnt/shared-esp`.

```sh
./gnomeos-install --iso /path/to/gnome_os_x86_64.iso \
  --target /mnt/gnomeos --esp /mnt/shared-esp --plan
```

Run the same command without `--plan` and type `INSTALL` to proceed. The installer seeds slot A from the ISO, records the filesystem mounts, copies the upstream kernel and loader into their EFI directories, and appends a GNOME OS entry to the UEFI boot order. It leaves existing EFI files and entries in place. After installation, unmount your filesystems and select **GNOME OS** from the firmware boot menu.

If installation is interrupted before the first boot, rerun with the same ISO and mount layout. GNOME OS dual boot is experimental upstream. Try the layout on a disposable disk or in a VM before relying on it.
