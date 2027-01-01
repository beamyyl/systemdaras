# !! This "fork" of Daras is made to have the base as Arch Linux instead of Artix. It's fully made by AI.
# Daras Linux 💧

**Daras Linux** is an Arch-based declarative and reproducible distribution.
(Daras = **D**eclarative **a**nd **r**eproducible **a**rch **s**ystem)

The installer bootstraps the base system using `pacstrap`, and installs `apk`, which is the custom **Daras Declarative System Sync Tool** (to not be confused with Alpine's `apk`).

## Wiki
Check out https://github.com/beamyyl/Daras/wiki for the documentation.

## Features

- **Declarative System Wrapper (`apk`)**: Built-in system management engine driven by the `/etc/daras/daras.conf` configuration file.
- **System Reconciliation**: `apk` automatically syncs installed packages, package blacklists, system services, users, user groups, shells, and user services.
- **Custom post-install cmdline**: The manifest has a `[1cmd]` section, where you can add any sort of command to be executed before booting in the actual system (like `passwd user`).

## Key Functions of `apk`

1. **Package Management**:
   - Automatically installs missing packages declared in the manifest.
   - Removes installed packages that are omitted from the manifest or listed in `blacklist`.
2. **System services**
   - Manages systemd units with `systemctl enable` and `systemctl disable`.
3. **User Accounts**:
   - Creates users declared via `[user:username]` with specified shells and groups.
   - Provisions user-level systemd services listed under `[user-services]`.
4. **System Settings**:
   - Enforces hostname in `/etc/hostname` and `/etc/hosts`.
   - Updates target timezone symlinks in `/etc/localtime`.
   - Generates and sets the system locale (`/etc/locale.gen`, `/etc/locale.conf`).
   - Manages `GRUB_CMDLINE_LINUX_DEFAULT`. 
   - Controls `/etc/sudoers.d/wheel` privileges based on `[sudo]` configuration (you can also use alternatives to sudo, such as doas).
   - Lets you run a set of commands right after the installation (before reboot) with `[1cmd]`.

## File Structure & Requirements

### Pre-installation Requirements
The installation script must be run from an **Arch Linux live ISO**.

The installer copies this fork’s `others/apk` to `/usr/local/bin/apk`. Update that file from this fork when upgrading the sync tool.

## Documentation
You can find the documentation by clicking [right here](Documentation.md).

## Declarative Configuration (`daras.conf`)

The system configuration is defined in `/etc/daras/daras.conf` (or passed to the installer). Below are two examples of the manifest template:

```ini
[system]
pkgs = { linux-zen linux-zen-headers linux-firmware sof-firmware base base-devel }

[bootmgr]
pkgs = { grub efibootmgr }
cmdline_linux = "loglevel=3 quiet"

[desktop]
metapkgs = { plasma }
pkgs = { konsole dolphin }

[packages]
pkgs = { sudo neovim git fastfetch fish }

[fonts]
pkgs = { ttf-iosevka-nerd }

[services]
pkgs = { dbus networkmanager cronie pipewire wireplumber pipewire-pulse sddm }
enabled = { NetworkManager cronie sddm }

[drivers]
pkgs = { vulkan-intel lib32-vulkan-intel libva-intel-driver lib32-libva-intel-driver intel-media-driver intel-ucode mesa }

[sudo]
wheel = allowed no_sudo_password

[hostname]
hostname = daras

[timezone]
timezone = UTC
locale = en_US.UTF-8

[user:beamy]
groups = { wheel audio video input }
shell = /usr/bin/fish

[user-services]
beamy = { pipewire wireplumber pipewire-pulse }
```

```ini
[system]
pkgs = { linux-lts linux-lts-headers linux-firmware sof-firmware base base-devel plymouth }

[bootmgr]
pkgs = { grub efibootmgr }
cmdline_linux = "loglevel=3 quiet splash"

[desktop]
metapkgs = { gnome }
pkgs = { ptyxis }

[packages]
pkgs = { opendoas neovim }
blacklist = { sudo gnome-calendar gnome-maps gnome-contacts gnome-font-viewer gnome-characters epiphany }

[fonts]
pkgs = { ttf-adwaitamono-nerd }

[services]
pkgs = { dbus networkmanager cronie pipewire wireplumber pipewire-pulse gdm }
enabled = { NetworkManager cronie gdm }

[drivers]
pkgs = { vulkan-nouveau lib32-vulkan-nouveau xf86-video-nouveau mesa lib32-mesa }

[hostname]
hostname = daras

[timezone]
timezone = Europe/Amsterdam
locale = en_US.UTF-8

[1cmd]
sh = "passwd alice && echo 'permit nopass :wheel' > /etc/doas.conf"

[user:alice]
groups = { wheel audio video input }
shell = /bin/bash
[user-services]
alice = { pipewire wireplumber pipewire-pulse }
```

## Use of AI in the project

Some parts of the project (particularly the installer's looks) were heavily AI-assisted. I openly acknowledge this rather than presenting all of the code as entirely human-written.
All AI-assisted code is reviewed and tested before being included in the project.
The overall project direction, design decisions, configuration format, and final implementation choices are still made by a human.

## License

Distributed under the GPL-3.0 License. See `LICENSE` for more information.
