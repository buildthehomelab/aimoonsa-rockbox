# Rockbox on the AiMoonsa Bluetooth MP3 player

A step-by-step guide to replacing the stock firmware on the
[AiMoonsa Bluetooth MP3 player with recorder](https://www.amazon.ca/dp/B09Q8QJXH5)
with [Rockbox](https://www.rockbox.org/), plus the firmware files to do it and
to go back.

The work here builds on other people's projects. See [Credits](#credits).

> **Use at your own risk.** Flashing firmware can leave a player unusable if
> something goes wrong. The SL6801 chip has a recovery mode in its boot ROM,
> so you can always write the stock firmware back (see
> [Going back to stock](#going-back-to-stock)). Even so, nothing here comes
> with any warranty.

## What works

| | |
|---|---|
| Screen | Works (ST7735S panel, needs the patch in this repo) |
| Touch keys (up, down, left, right, centre, menu, back) | Work |
| Vol+ / Vol− | Change the volume on every screen |
| Power key | Select. Hold for about 3 seconds to switch off |
| Music playback, plugins and games | Work |
| Bluetooth headphones | Work. Tested with Shokz OpenRun: pairing, music and volume |
| Wired headphone sound quality, FM radio, recording | Not tested yet |

## Is this guide for your player?

This guide was written for one player:

- **Name on the box:** AiMoonsa, Bluetooth MP3 player with recorder (the Amazon link above).
- **Firmware version:** `yp3_2.0.46_2607111`. To find yours, go to **Settings > Information**.
- **Chip:** Smartlink SL6801, the chip the community calls "YP3".

To check the chip, plug the player into a computer. In card-reader mode it
shows up as USB id `301a:2801`, named `SMTLINK CARDREADER`.

If your firmware version is different, the steps may still work, but
**back up your own flash first** (step 3) and keep that backup safe.

## What you need

- The player, with a microSD card in it (the card holds Rockbox's files).
- A USB data cable.
- A Mac or a Linux computer. Windows can work with the flasher's
  [libusb driver notes](https://github.com/ilyakurdyukov/smartlink_flash#build),
  but this guide doesn't cover it.
- The files from this repo's
  [Releases page](https://github.com/buildthehomelab/aimoonsa-rockbox/releases):
  - `aimoonsa-rockbox-yp3-touchkeys-v1.bin`: the Rockbox firmware.
  - `aimoonsa-rockbox-card-v1.zip`: Rockbox's files for the microSD card.
  - `aimoonsa-stock-yp3_2.0.46.bin`: the original firmware, to go back.
  - `SHA256SUMS`: checksums for the files above.

Check the downloads:

```bash
shasum -a 256 -c SHA256SUMS
```

## Step 1: Build the flasher

The flasher is `smtlink_dump` from
[ilyakurdyukov/smartlink_flash](https://github.com/ilyakurdyukov/smartlink_flash).
It needs libusb:

- **Mac:** `brew install libusb`
- **Debian/Ubuntu:** `sudo apt install libusb-1.0-0-dev`

Then build it.

**Linux:**

```bash
git clone https://github.com/ilyakurdyukov/smartlink_flash
cd smartlink_flash
make
```

**Mac.** macOS has a built-in driver for the USB storage device, so the
flasher has to be told to detach it:

```bash
git clone https://github.com/ilyakurdyukov/smartlink_flash
cd smartlink_flash
make CFLAGS="-O2 -Wall -std=c99 -DUSE_LIBUSB=1 -DLIBUSB_DETACH=1 -I$(brew --prefix)/include/libusb-1.0" LIBS="-L$(brew --prefix)/lib -lusb-1.0"
```

Every command below runs `./smtlink_dump` from this folder with `sudo`,
because it talks to the USB device directly.

## Step 2: Check that the flasher sees the player

Turn the player on and plug it in. It should show up as a USB drive. Then run:

```bash
sudo ./smtlink_dump --id 301a:2801 inquiry
```

You should see `SMTLINK CARDREADER`. On a Mac the drive disappears after
this, which is normal. Unplug the player and plug it back in to get it back.

## Step 3: Back up your player's flash

Do this even though the original firmware is included here. Your own
backup also keeps your player's settings and Bluetooth calibration.

```bash
sudo ./smtlink_dump --id 301a:2801 flash_id read_flash 0 2M my-player-backup.bin
```

You should get a 2 MB file (2,097,152 bytes). Keep it somewhere safe.

## Step 4: Put Rockbox's files on the microSD card

1. Plug the player in so the card shows up as a drive.
2. Unzip `aimoonsa-rockbox-card-v1.zip` onto the **top level** of the card.
   You should end up with a `.rockbox` folder next to your music. The
   folder name starts with a dot, so it may be hidden. On a Mac, press
   Cmd+Shift+. in Finder to show hidden files.
3. **Mac only:** macOS adds hidden `._` files that Rockbox doesn't need.
   Remove them (replace `AiMoonsa` with your card's name):

   ```bash
   dot_clean -m /Volumes/AiMoonsa/.rockbox
   ```

4. Eject the card properly and unplug the player.

The card files and the firmware come from the same build and have to
match. Use this zip, not the card files from another Rockbox release,
or plugins won't open.

## Step 5: Put the player in download mode

1. Switch the player **off**.
2. **Hold Vol−** and plug in the USB cable while still holding it.
3. The screen stays off. Check that the player shows up in download mode:

   ```bash
   sudo ./smtlink_dump inquiry
   ```

   You should see `SMTLINK DEVICE`, USB id `301a:2800`.

If the player starts up normally instead, unplug it, switch it off and try
again. It can take a couple of tries. If Vol− never works for you, try the
other keys: the
[flasher's notes](https://github.com/ilyakurdyukov/smartlink_flash#chip-identification)
say the boot key varies from player to player.

## Step 6: Write Rockbox

```bash
sudo ./smtlink_dump init write_flash 0xe000 0xe000 0x142000 aimoonsa-rockbox-yp3-touchkeys-v1.bin
```

This writes only the firmware area (`0xE000` to `0x150000`). It doesn't
touch the bootloader, the boot ROM, or your settings and Bluetooth
calibration at the end of the flash.

Unplug the player and switch it on. You should see the Rockbox boot
screen, then the main menu.

## Using it

| Key | Menus | Now Playing |
|---|---|---|
| Up / Down (touch) | Move | Volume. Hold Up to stop |
| Left (touch) | Back | Previous track (hold to rewind) |
| Right (touch) | Open | Next track (hold to fast forward) |
| Centre (touch) or Power | Select. Hold for the context menu | Play/pause. Hold for the menu |
| Back (touch) | Back | Previous track |
| Menu (touch) | Main menu | Playback menu |
| Vol+ / Vol− | Volume | Volume |
| Power, held for about 3 s | Switch off | Switch off |

### Bluetooth headphones

1. Put the headphones in pairing mode.
2. On the player, go to **Settings > Bluetooth** and turn **Bluetooth** on.
3. Choose **Scan**, then pick your headphones from the list.
4. Wait for the status to change to **Connected**, then play music.
   Vol+ and Vol− change the volume.

Paired headphones are listed under **Paired**. Turn on auto-connect in
the same menu to reconnect them automatically.

The player's Bluetooth address and radio calibration come from the
settings the stock firmware saved at the end of the flash. The steps in
this guide never write that area.

### Copying music

To copy music, plug the player in while Rockbox is running. It shows up as
a USB drive, the same as before.

## Going back to stock

Put the player in download mode (step 5), then write the original firmware
back. Use your own backup from step 3, or `aimoonsa-stock-yp3_2.0.46.bin`
from this repo:

```bash
sudo ./smtlink_dump init write_flash 0xe000 0xe000 0x142000 my-player-backup.bin
```

You can leave the `.rockbox` folder on the card. The stock firmware
ignores it.

## What was changed, and why

The YP3 Rockbox port by jaydens-tasty-slop targets SL6801 players that use
a GC9106 screen and physical buttons. This AiMoonsa model differs in three
ways. [`patches/rockbox-yp3-aimoonsa.patch`](patches/rockbox-yp3-aimoonsa.patch)
handles each one, behind its own build switch:

1. **Screen (`YP3_LCD_ST7735S`).** The panel is an ST7735S, not a GC9106,
   so the official image shows a garbled picture. The patch sends the
   stock firmware's own ST7735S start-up sequence (frame rate, power,
   gamma, then MADCTL `0xC8`, no inversion, no offset). The LCD
   controller's timing was already identical to stock.
2. **Touch keys (`YP3_TOUCH_KEYS`).** The up, down, left, right, centre,
   menu and back pads are read by a touch chip at I2C address `0x2C`. It
   sits on the same bus the port already uses for the FM radio. The patch
   sends the stock start-up register sequence, then reads register `0x31`.
   One bit per key, in the stock firmware's order: down, left, up, centre,
   right, menu, back.
3. **Volume keys (`YP3_TOUCH_KEYS`).** Vol+ and Vol− sit on the analogue
   key ladder at different levels than on the YP3: below `0x150` is Vol+,
   below `0x490` is Vol−. They get their own buttons and change the volume
   on every screen (`HAVE_VOLUME_IN_LIST`). That setting changes Rockbox's
   plugin ID, which is why this release has its own card zip.

The power key acts as Select, as on every YP3 player.

## Building it yourself

The firmware is built from
[jaydens-tasty-slop/rockbox](https://github.com/jaydens-tasty-slop/rockbox)
at commit `822b9f5e999122bc25738fc9746bb7a17bb48fa6` (release
`822b9f5e99-261122`), plus the patch in this repo. Build it with Arm GNU
Toolchain 10.3-2021.10.

1. Get the source:

   ```bash
   git clone https://github.com/jaydens-tasty-slop/rockbox
   cd rockbox
   git checkout 822b9f5e999122bc25738fc9746bb7a17bb48fa6
   git apply /path/to/aimoonsa-rockbox/patches/rockbox-yp3-aimoonsa.patch
   ```

2. Build. The port's release script
   [`tools/yp3/release.sh`](https://github.com/jaydens-tasty-slop/rockbox/blob/master/tools/yp3/release.sh)
   shows the full process. Use these defines in `EXTRA_DEFINES`:

   ```
   -DYP3_RECOVERY_WATCHDOG -DYP3_LCD_ST7735S -DYP3_TOUCH_KEYS
   ```

   On a Mac, build on a case-sensitive disk (for example a case-sensitive
   APFS disk image). Otherwise some Arduboy plugins fail, because
   `SPI.h` clashes with `spi.h`.

3. `tools/yp3/package.py` places the firmware into a 2 MB image of your
   own stock flash. `codecs.flash` then goes in at `0xE0000`.

## About the firmware files

- **`aimoonsa-stock-yp3_2.0.46.bin`** is a full 2 MB read of an unmodified
  player on stock firmware `yp3_2.0.46_2607111`. It is the manufacturer's
  firmware, shared only so owners can restore their own players.
- **`aimoonsa-rockbox-yp3-touchkeys-v1.bin`** is that same image with
  Rockbox written to `0xE000`–`0x150000`.

In both files the last 16 KB (`0x1FC000`–`0x200000`, the player's
settings and Bluetooth pairing area) is blanked to `0xFF`. It held
personal data from the original player. The commands in this guide
never write that area, so your own player keeps its settings.

## Credits

None of this would exist without:

- **[jaydens-tasty-slop/rockbox](https://github.com/jaydens-tasty-slop/rockbox)**:
  the YP3 (SL6801) Rockbox port, with its drivers, Bluetooth stack, games
  and release tooling. Everything here is a small patch on top of it.
- **[jaydens-tasty-slop/rockslop](https://github.com/jaydens-tasty-slop/rockslop)**:
  the port's official flasher. It refuses this player's 2.0.46 boot
  sectors, which is why this guide uses smtlink_dump instead.
- **[ilyakurdyukov/smartlink_flash](https://github.com/ilyakurdyukov/smartlink_flash)**:
  the `smtlink_dump` tool used to back up and write the flash, plus its
  notes on the SL6801's USB modes.
- **[dbrant/SL6801_player](https://github.com/dbrant/SL6801_player)**:
  reverse-engineering notes on the SL6801 (memory map, flash layout), used
  to find the touch-key and screen code in the stock firmware.
- **[zeroproj/OpenPod](https://github.com/zeroproj/OpenPod)**:
  related firmware work on YP3 players.
- **[The Rockbox project](https://www.rockbox.org/)** and its many
  contributors.

## Licence

Rockbox is free software under the GNU General Public License, version 2
or later. The patch in this repo is under the same licence. The source for
the Rockbox firmware and card files is the upstream commit above plus
[`patches/rockbox-yp3-aimoonsa.patch`](patches/rockbox-yp3-aimoonsa.patch).

The stock firmware belongs to its manufacturer. This repo is not
affiliated with AiMoonsa, Smartlink or the Rockbox project.
