# Ubuntu Recovery Sheet (btrfs + Timeshift)

For the Photon PC. Keep a copy on your phone: the live USB has no copy of this.

## Your layout

- Root `/` is the btrfs subvolume `@` on `/dev/nvme1n1p4`, UUID `45450abd-9e24-43fb-9040-e9c0bf4a5bd3`
- `/home` is a separate btrfs filesystem on `nvme1n1p5`, UUID `2089e824-940a-4ece-b6e8-5f2e54fb9bda`. A system restore never touches it.
- EFI partition is `nvme1n1p3` (vfat), UUID `1B47-3F2D`, mounted at `/boot/efi`. Snapshots do NOT cover it.
- Windows boots from the other disk (`nvme0n1`). Don't touch it.
- Timeshift snapshots live at `timeshift-btrfs/snapshots/<NAME>/@` on the top level of the btrfs volume.
- Baseline snapshot, never auto-deleted: `2026-12-06_03-57-10` ("clean after conversion")

## Pick the right level

1. Ubuntu boots but something is broken: Level 1
2. Ubuntu won't boot after an update: Level 2, then Level 1
3. Ubuntu won't boot at all, internet available: Level 3
4. Ubuntu won't boot at all, no internet: Level 4
5. GRUB menu or EFI is broken (no Ubuntu entry, GRUB error): Level 5

## Level 1: Restore from inside Ubuntu

1. Open Timeshift.
2. Select the snapshot you want, click Restore.
3. Keep the defaults. Leave bootloader reinstall unchecked unless GRUB is the problem.
4. Reboot when asked.

Timeshift also saves a "Before restoring ..." snapshot so you can undo the restore. Delete it once you're happy.

## Level 2: Boot an older kernel

1. At power-on, hold **Shift** (or tap **Esc**) to show the GRUB menu.
2. Choose **Advanced options for Ubuntu**.
3. Pick the older kernel (not the first one in the list).
4. If it boots, go to Level 1.

## Level 3: Timeshift from the live USB (needs internet)

1. Boot the live USB and choose **Try Ubuntu**. Connect to the internet.
2. Open a terminal and run:

```
sudo apt update
sudo apt install timeshift
sudo timeshift-gtk
```

3. Timeshift should find the snapshots on `nvme1n1p4`. Select the device, pick a snapshot, restore.
4. Tick the bootloader reinstall option only if GRUB itself is broken.
5. Reboot and remove the USB.

## Level 4: Manual restore (no internet, no Timeshift)

Boot the live USB (**Try Ubuntu**), open a terminal:

```
sudo mkdir -p /mnt/top
sudo mount -o subvolid=5 /dev/disk/by-uuid/45450abd-9e24-43fb-9040-e9c0bf4a5bd3 /mnt/top
ls /mnt/top
ls /mnt/top/timeshift-btrfs/snapshots/
```

Check that you see `@` and a list of snapshot names. Choose a snapshot name, then:

```
sudo mv /mnt/top/@ /mnt/top/@broken
sudo btrfs subvolume snapshot /mnt/top/timeshift-btrfs/snapshots/SNAPSHOT_NAME/@ /mnt/top/@
ls /mnt/top/@/etc/fstab
sudo umount /mnt/top
sudo reboot
```

Replace `SNAPSHOT_NAME`, for example `2026-12-06_03-57-10`. The restored `@` is a writable copy, and its fstab and GRUB config already use `subvol=@`, so it boots without further changes. The snapshot itself stays untouched.

If the system works afterward, free the space with:

```
sudo mkdir -p /mnt/top
sudo mount -o subvolid=5 /dev/disk/by-uuid/45450abd-9e24-43fb-9040-e9c0bf4a5bd3 /mnt/top
sudo btrfs subvolume delete /mnt/top/@broken
sudo umount /mnt/top
```

If `mv` or `snapshot` fails, stop and re-check the names with `ls`. Never delete `@` itself before you have a new one in place.

## Level 5: Repair GRUB from the live USB

Use this when the boot menu is missing or GRUB shows an error, but `@` is fine.

```
sudo mount -o subvol=@ /dev/disk/by-uuid/45450abd-9e24-43fb-9040-e9c0bf4a5bd3 /mnt
sudo mount /dev/disk/by-uuid/2089e824-940a-4ece-b6e8-5f2e54fb9bda /mnt/home
sudo mount /dev/disk/by-uuid/1B47-3F2D /mnt/boot/efi
for d in dev dev/pts proc sys run; do sudo mount --bind /$d /mnt/$d; done
sudo mount --bind /sys/firmware/efi/efivars /mnt/sys/firmware/efi/efivars
sudo chroot /mnt /bin/bash
```

Inside the chroot:

```
update-grub
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu
exit
```

Then leave and reboot:

```
sudo umount -R /mnt
sudo reboot
```

Expected: `grub-install` ends with "Installation finished. No error reported." and `update-grub` lists `/@/boot/...` kernel paths. The live USB must have booted in UEFI mode (`ls /sys/firmware/efi` shows files).

A copy of the old EFI folder is in `/home/ma/btrfs-convert-backup/EFI-folder`. It is from before the conversion, so only use it as a last resort.

## After any recovery

1. Check `findmnt /` shows `subvol=/@`.
2. Check `sudo timeshift --list` shows your snapshots.
3. Take a fresh snapshot: `sudo timeshift --create --comments "after recovery" --tags O`

## Not covered by any of this

- Files in `/home`: restores never touch them, and snapshots don't contain them. Keep a separate backup on another disk.
- A failed drive: snapshots and files sit on the same disk.
- The EFI partition: fix it with Level 5.
