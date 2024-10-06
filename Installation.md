# New NixOS Install

Follow the steps below when installing NixOS for the first time on a system. These steps will initialize the system with this repo's config instead of the default.

These instructions are adapted from the [NixOS Manual](https://nixos.org/manual/nixos/stable/#ch-installation).

## Obtaining the installer

**Download the appropriate ISO image for your system from the [NixOS website](https://nixos.org/download/#nixos-iso).** Since most of the installation process takes place in the terminal, you can get away with using the minimal image. If you're more comfortable with a graphical environment, feel free to go for the Gnome or Plasma versions.

**Write the installer to a flash drive.** Using an application such as [Rufus](https://rufus.ie/en/), [USBImager](https://bztsrc.gitlab.io/usbimager/), or [balenaEtcher](https://etcher.balena.io/), follow the prompts in the program to select the ISO and flash it to a USB drive or any removable storage device. 

- You can also flash the drive using the terminal on [Linux](https://nixos.org/manual/nixos/stable/#sec-booting-from-usb-linux) and [macOS](https://nixos.org/manual/nixos/stable/#sec-booting-from-usb-macos).

> [!WARNING]
> This will destroy ALL data on the drive, so be sure to use a spare or one that doesn't hold any valuable data.

**Plug in the drive and turn on (or restart) the computer, then enter the Boot Manager.** When the computer POSTs (reaches the manufacturer's logo), enter the BIOS/UEFI settings or the Boot Manager by pressing the corresponding key on your keyboard. It'll usually say on the POST screen; however, if it does not, it is often any of the following: ESC, DEL, F2, F10, F12.

**Select the drive you flashed with the installer to boot from.** You can most likely use the arrow keys to highlight the drive, then press the *Enter* key on your keyboard. If presented with a choice between BIOS and UEFI, select ***UEFI***.

You should now be taken to the environment you chose when downloading the ISO, whether a desktop environment or a command line for the minimal image. **Before proceeding, open the terminal (if using a graphical installer) and elevate your session by running `sudo -i` or `sudo su -` so all commands are run as root.**

## Formatting the drive

The next phase of the process is to format the computer's internal drive. I prefer my systems to have a 512 MB FAT32 boot partition (if using UEFI), a Linux Swap partition equal to or 4GB greater than the computer's RAM size, and the rest of the disk being a Btrfs root partition.

> [!WARNING]
> This will destroy ALL data on the drive. If you have an existing OS to dual boot or data on the drive you would like to keep, please format the drive according to your needs.

### Encrypted storage

***Full instructions on installation with an encrypted disk will be written at a later date.*** The installation method I prefer will require you to enter a password to decrypt the disk upon booting the system. While I would like to have the encryption key stored on the system's TPM chip for simplicity's sake, I don't want to sign NixOS's Linux Kernel package myself.

For the time being, you can refer to the instructions [here](https://gist.github.com/mara-schulke/43e2632ce73d94028f50f438037c1578). Note that your swap partition will not be encrypted with this method.

### Unencrypted storage

> [!NOTE]
> These instructions assume your main drive is `/dev/sda`. You can also safely ignore `parted`'s informational message about needing to update /etc/fstab.

**Create the disk's partition table.** This essentially determines how the other partitions on the drive will be laid out. Be sure to replace `[TABLE]` with the appropriate choice for your system:

- **For UEFI systems,** create a `gpt` table.
- **For BIOS systems,** create a `msdos` (MBR) table.

```bash
parted /dev/sda -- mklabel [TABLE]
```

**Add the root partition.** This will fill the disk except for 512 MB at the start of the drive and your swap size at the end (using 16GB as an example).

> [!TIP]
> **For BIOS systems,** you can maximize your storage space by replacing `512MB` with `1MB`. This is because you will not need a boot partition.

```bash
parted /dev/sda -- mkpart root btrfs 512MB -16GB
```

**Add the swap partition.** I recommend matching your system's RAM and adding an extra 4GB--if needed. I haven't ran through this process on a system with more than 16GB of RAM, so if you have an excessive amount of memory, you can probably get away with a 16GB swap.

```bash
parted /dev/sda -- mkpart swap linux-swap -16GB 100%
```

**For UEFI systems, add the boot partition.** This creates an EFI system partition (ESP) using the initially reserved 512MB at the start of the disk.

```bash
parted /dev/sda -- mkpart ESP fat32 1MB 512MB
```

```bash
parted /dev/sda -- set 3 esp on
```

**Format each of the partitions.** This actually initializes the file systems on each partition we allocated above. ***For BIOS systems, skip the `mkfs.fat` command.***

```bash
mkfs.btrfs -L nixos /dev/sda1
```

```bash
mkswap -L swap /dev/sda2
```

```bash
mkfs.fat -F 32 -n boot /dev/sda3
```

## Installation

*This is where the fun begins.*

**Mount the root file system we just created (where NixOS should be installed) at `/mnt`.** Assuming you followed the exact instructions above, this should be `/dev/sda1`.

```bash
mount /dev/sda1 /mnt
```

**For UEFI systems, mount the boot partition at `/mnt/boot`.** This maps the ESP to `/boot` when the system is fully installed and allows us to install our boot loader.

```bash
mkdir -p /mnt/boot
```

```bash
mount -o umask=077 /dev/sda3 /mnt/boot
```

**Activate the new swap partition.** This will help give the system some extra resources during the installation process.

```bash
swapon /dev/sda2
```

**Download the system config files.** This will download the latest config from the main branch and setup the `/etc/nixos` folder as a Git repo to easily fetch updates.

```bash
mkdir -p /mnt/etc/nixos
```

```bash
nix --experimental-features "nix-command flakes" run github:justinhschaaf/nixos-config#jsinstall -- /mnt/etc/nixos/
```

**Generate the hardware config.** You probably have a different hardware setup than I do--or a different one than what's present in the repo. Use the command below to generate the hardware-configuration.nix for your system, making sure to replace the output path with the system you're trying to build (for example, if you'd like to install the `tortelli`/server config files, set the output to **server-hardware.nix**). Find a full list [here](https://github.com/justinhschaaf/nixos-config/tree/main/systems).

```bash
nixos-generate-config --root /mnt --show-hardware-config > /mnt/etc/nixos/systems/server-hardware.nix
```

**Increase the open file limit.** During the course of installation, the system may have to compile or copy some packages that cause it to exceed the maximum number of files a single process can have open. This can easily be raised to ensure a smooth install experience.

```bash
ulimit -n 1048576
```

**Do the install.** Be sure to replace `[SYSTEM]` with the hostname of the config you would like to install. You can view a full list of available options [here](https://github.com/justinhschaaf/nixos-config/blob/main/flake.nix). The name to specify is present after each `nixosConfigurations` entry, e.g. `tortelli`.

```bash
nixos-install --flake path:/mnt/etc/nixos#[SYSTEM] --no-root-passwd
```

Assuming everything went well, you should be able to reboot the system and sign into the account for the installed configuration, likely `sysadmin` or `justinhs`. Be sure to change the password with `passwd`.

```bash
shutdown now -r
```

# Existing NixOS System

> [!IMPORTANT]
> Make sure to manually backup your current `/etc/nixos` config before proceeding with the installation. As of writing, the install script ***DOES NOT DO SO AUTOMATICALLY AND WILL OVERRIDE YOUR CONFIG***.

> [!NOTE]
> All commands below must be run as root in order to properly save the files. You can elevate your session by running `sudo -i` or `sudo su -` so you don't have to repeatedly type `sudo`.

**Download the system config files.** This will download the latest config from the main branch and setup the `/etc/nixos` folder as a Git repo to easily fetch updates.

```bash
nix --experimental-features "nix-command flakes" run github:justinhschaaf/nixos-config#jsinstall -- /etc/nixos/
```

**Generate the hardware config.** You probably have a different hardware setup than I do--or a different one than what's present in the repo. Use the command below to generate the hardware-configuration.nix for your system, making sure to replace the output path with the system you're trying to build (for example, if you'd like to install the `tortelli`/server config files, set the output to **server-hardware.nix**). Find a full list [here](https://github.com/justinhschaaf/nixos-config/tree/main/systems).

```bash
nix-shell -p nixos-install-tools --run "nixos-generate-config --root /mnt --show-hardware-config > /etc/nixos/systems/server-hardware.nix"
```

**Rebuild the system with the new config.** Be sure to replace `[SYSTEM]` with the hostname of the config you would like to install. You can view a full list of available options [here](https://github.com/justinhschaaf/nixos-config/blob/main/flake.nix). The name to specify is present after each `nixosConfigurations` entry, e.g. `tortelli`.

```bash
nixos-rebuild boot --flake path:/etc/nixos#[SYSTEM]
```

Assuming everything went well, you should be able to reboot the system and sign into the account for the installed configuration, likely `sysadmin` or `justinhs`. Be sure to change the password with `passwd`.

```bash
shutdown now -r
```

# Troubleshooting

## Change root

In the event you can't sign into the system, it's possible to enter the system from the installer and run the `passwd` command to update your password. [Obtain an installer and enter a live boot environment](#obtaining-the-installer), then mount your system's partitions as described in the [Installation section for a new install](#installation). Finally, run `nixos-enter`.

[Consult the wiki for more details on this process.](https://wiki.nixos.org/wiki/Change_root)

## Incorrect permissions on `/mnt`

If you used a different method to partition the system's disk, you may encounter an error message like the one below:

```
path /mnt should have permissions 755, but had permissions 700. Consider running 'chmod o+rx /mnt'.
```

At this point, ***DO NOT FOLLOW ITS SUGGESTION TO RUN CHMOD***. This error message is caused by the partition you're installing NixOS to not properly being flagged as `root`. It also causes a bunch of nasty permissions issues after install to the point where most applications won't run whatsoever (including Hyprland).

- **If using `parted`** as the instructions above say to do, make sure you set the brtfs partition as type `root`.
- **If using a graphical disk partition tool** such as GParted or GNOME Disks, I'm honestly not certain how to flag the partition properly. I'd recommend using the workaround below.
- Another workaround is to install NixOS using the graphical (Calamares) installer. Either let the installer partition the disk as it wants, or if manually partitioning the disk, edit the flags on your main partition and make sure to select `root` (the installer won't even let your proceed if you don't).