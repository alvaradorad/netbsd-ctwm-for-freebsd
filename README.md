# netbsd-ctwm-for-freebsd
Adaptation of NetBSD's ctwm configuration for FreeBSD. It provides a clean, fast, and flexible desktop environment that works seamlessly with both mouse and keyboard workflows, combining a lightweight footprint with powerful window management.

<img width="1366" height="768" alt="Screenshot_2026-11-29_08-02-41" src="https://github.com/user-attachments/assets/94ffd2ab-61c4-4aa9-8844-9a95e69038f9" />
<img width="1366" height="768" alt="Screenshot_2026-11-29_23-21-45" src="https://github.com/user-attachments/assets/ef071026-0893-4d5c-a6e4-aa10d40c0812" />

## Prerequisites

Install `ctwm`, the `spleen` bitmap font, and the included utilities on FreeBSD:

```sh
pkg install ctwm spleen-font mixertui bsdtris xedit numlockx
```

## Installation

1. Copy the configuration files to your home directory (`~/`):
   ```sh
   cp .ctwmrc .ctwm_app_menu .ctwm_font_size .xinitrc ~/
   ```

2. Make the helper scripts executable:
   ```sh
   chmod +x ~/.ctwm_font_size ~/.ctwm_app_menu
   ```

3. Copy the font configuration file so Xorg can locate the *spleen* font (as `root`):
   ```sh
   cp 10-fonts.conf /usr/local/etc/X11/xorg.conf.d/
   ```
   
4. Start your X session:
   ```sh
   startx
   ```


