# zmk-keyboard-cygnus

ZMK module for my handwired [Dactyl Cygnus](https://github.com/juhakaup/keyboards/tree/main/Cygnus%20v1.0) 4x6
(27 keys per half) with an RP2040 Pro Micro in each half, wired split over TRRS.
The keymap is ported from [zmk-keyboard-budgie](https://github.com/antonlundstroem/zmk-keyboard-budgie).

Shields: `cygnus_left` (central, plug USB in here) and `cygnus_right`, both on board `sparkfun_pro_micro_rp2040`.

## Required hardware change: two data wires on the TRRS

The RP2040 has no Bluetooth, so the halves must talk over the cable. ZMK's wired split
(still marked experimental) only supports **full-duplex UART**: TX on one half goes to RX on the other,
in both directions. The single-wire link QMK used (one data wire on GP1) does not work with ZMK,
not even on ZMK `main` as of Dec 2026.

The PJ-320 jacks have a spare contact, so this takes three solder joints and a **4-pole TRRS cable**:

| TRRS contact                   | Left half              | Right half                    |
| ------------------------------ | ---------------------- | ----------------------------- |
| VCC contact                    | VCC (unchanged)        | VCC (unchanged)               |
| GND contact                    | GND (unchanged)        | GND (unchanged)               |
| data contact used today        | GP1 / RX (unchanged)   | **move from GP1 to GP0 / TX** |
| spare contact (new wire)       | **GP0 / TX**           | **GP1 / RX**                  |

So each data line connects one half's TX to the other half's RX. GP0 is the Pro Micro's `TX`/`D1` pin and GP1 is `RX`/`D0`.
After this, the old QMK firmware's single-wire link won't work any more.

Never plug or unplug the TRRS cable while either half is powered.

## Building

In `zmk-config`, add the module to `config/west.yml`:

```yaml
    - name: zmk-keyboard-cygnus
      remote: antonlundstroem
      revision: main
```

and both halves to `build.yaml`:

```yaml
  - board: sparkfun_pro_micro_rp2040
    shield: cygnus_left
  - board: sparkfun_pro_micro_rp2040
    shield: cygnus_right
```

## Flashing

Flash `cygnus_left` to the left half and `cygnus_right` to the right half: put the half in its
bootloader, then copy the `.uf2` onto the `RPI-RP2` drive.

- First time (QMK is still on it): hold BOOT while tapping RESET, or while plugging in.
- After that, with ZMK running (left half on USB, cable connected):
  - left half: hold Backspace (NUM) and press the top-left corner key
  - right half: hold Esc (NAV) and press the top-right corner key

## Keymap

The budgie's 32 keys map onto the 3x5 alpha block plus the middle and inner thumb keys, with the same
layers, home row mods and combos. Keys the budgie doesn't have (number row, outer columns, Z and / slots,
outer thumbs) get the old QMK Cygnus keys on the base layer and are transparent on the other layers.
