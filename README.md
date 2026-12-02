# NetBSD ctwm configuration for FreeBSD

NetBSD's `ctwm` configuration adapted to work directly on FreeBSD, keeping the same file organization as the original.

<img width="1366" height="768" alt="captura1" src="https://github.com/user-attachments/assets/f3087b84-9d83-4b46-856d-4cef780d4571" />
<img width="1366" height="768" alt="captura2" src="https://github.com/user-attachments/assets/bc0355c1-c7a9-4bc2-8823-e816eaa9f7d6" />


## Setup

1. Install the required packages:
   ```sh
   pkg install ctwm bsdtetris mixertui ico numlockx xedit glx-utils spleen-font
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
