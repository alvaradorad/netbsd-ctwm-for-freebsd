# NetBSD ctwm configuration for FreeBSD

NetBSD's `ctwm` configuration adapted to work directly on FreeBSD, keeping the same file organization as the original.

## Screenshots

![Desktop layout](captura1.png)

![2x2 terminal grid](captura2.png)

## Setup

1. Install the required packages:
   ```sh
   pkg install ctwm bsdtetris mixertui ico numlockx xedit glx-utils
   ```

2. Copy the configuration files to your home directory:
   ```sh
   cp .ctwmrc .ctwm_app_menu .ctwm_font_size .xinitrc ~/
   ```

3. Make the helper scripts executable:
   ```sh
   chmod +x ~/.ctwm_app_menu ~/.ctwm_font_size
   ```

4. Copy the font configuration file to the Xorg directory (as root):
   ```sh
   cp 10-fonts.conf /usr/local/etc/X11/xorg.conf.d/
   ```

5. Start your X session:
   ```sh
   startx
   ```

## Credits

Original configuration by Nia Alarie for NetBSD.
