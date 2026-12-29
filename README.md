# Lefty MMO Mouse – left-handed MMO mouse

**A small, light, wireless MMO mouse for left-handers, with 12 thumb keys. 3D-printed, built on the electronics of a SteelSeries Aerox 9 Wireless.**

![Render of the red mouse with 12 keys on its right side](images/hero.jpg)

▶ **[Watch the assembly video](assembly.mp4)** (1 minute, no sound)

## Why?

Because there fucking isn't one.

I wanted a light, wireless, left-handed MMO mouse with 12 thumb buttons. I couldn't find one, so I made it myself.

## What it is

A new shell for the Aerox 9 Wireless. The original is right-handed only. Here the 12 keys sit on the right side, under your **left** thumb.

| | This shell | Original Aerox 9 Wireless |
|---|---|---|
| Length × width | 112 × 58 mm (without the keys) | 128.8 × 68.2 mm |
| Height | about 35 mm with the wheel | 42.1 mm |
| Weight | printed parts: about 37 g in ABS, 45 g in PETG (calculated); complete mouse not weighed yet | 89 g |

It might be the lightest wireless left-handed MMO mouse out there. Know a lighter one? Open an issue and tell me.

## Features

The electronics stay stock, and the shell is designed to keep every function:

- 2.4 GHz, Bluetooth and USB-C
- 12 thumb keys, each with its own shape
- left and right click
- wheel: scroll, click, tilt left and right
- DPI button

That's 18 programmable buttons, same as the original.

## Gallery

These are renders of the model, not photos of a print.

| | |
|---|---|
| ![Thumb side](images/thumb_keys.jpg) | ![Front with USB-C port](images/front_usb_c.jpg) |
| ![Rear](images/rear.jpg) | ![Top](images/top.jpg) |
| ![Bottom](images/bottom.jpg) | ![Exploded view](images/exploded.jpg) |

## Status

Work in progress. I'm printing and fitting it now.

- The wheel mount and the button mount are new and haven't been proven on a finished mouse yet.
- The edge of the left button passes very close to the blue part beside the wheel. If it rubs, file that edge a little from below.
- Strength was only calculated, not tested on real parts.

## What you need

- a SteelSeries Aerox 9 Wireless (electronics, battery, wheel and its screws)
- an FFC/FPC flat cable: 8-pin, 0.5 mm pitch, 80–100 mm long, with contacts on the same sides as on the original cable
- an 11–12 mm piece of 1.75 mm filament, which locks the wheel
- 5 mouse feet, 5 mm in diameter, 0.7–0.8 mm thick

All the screws are the small Phillips (+) screws from the original mouse. They cut their own thread in the plastic, so don't buy metric machine screws, and don't overtighten them.

| Where | Phillips (+) screws |
|---|---|
| Main board | 4 |
| Top cover | 2 |
| Thumb panel | 2 |
| Key board | 1, with a washer |

## Files

STL files for printing are in [`stl/`](stl), and STEP files for editing are in [`step/`](step).

| File | Print | Supports |
|---|---|---|
| `body` | 1 | no |
| `main_buttons` or `main_buttons_tilted_35deg` | one of them: left and right button in one piece | yes |
| `top_cover` | 1 | yes |
| `thumb_panel` | 1 | no |
| `dpi_button` | 1 | no |
| `all_12_keys` (or single keys in `keys/`) | 1 set | no |

![All printed parts](images/all_parts.jpg)

## Printing

- **Material:** ABS scaled to about 100.6% for shrinkage, or PETG at 100%
- **Nozzle:** 0.4 mm
- **Walls:** 3, Arachne wall generator
- **Layers:** 0.12–0.2 mm, keys 0.08–0.12 mm
- **Orientation:** print the files as they are, don't rotate them. This matters most for the main buttons, because they flex with every click and could split between layers if printed standing up.
- **Main buttons:** the flat file gives the cleaner top. The tilted one is upside down at 35° and needs far fewer supports, but they touch the visible side. Use tree supports and a brim for both.
- **Top cover:** it can also stand on end, screw tab up. That needs far fewer supports, but makes the hooks and the tab weaker. Use a brim.

### Fit

- **Thumb keys:** a tight fit, so that they don't rattle. The gap in the model is 0.28 mm on each side. If a key sticks, sand its sides a little. If it still moves in and out, put a thin piece of tape on its back.
- **Wheel:** its front pin sits in a U-shaped notch, and a piece of filament above it keeps it from popping out. If the filament won't go in, or the wheel doesn't turn and tilt freely, clear the two holes with a 2 mm drill turned by hand.

## Assembly

1. **Disconnect the battery before you do anything else.**
2. Put the electronics in from the top and screw down the main board with 4 screws. They may go at most 4.5 mm into the plastic.
3. Set the wheel's pin in the notch and push the filament through. If it slides, flatten one end slightly.
4. Drop the main buttons onto the two front posts and set the DPI button on its switch.
5. Reconnect the battery. Check that no cable is pinched and that the battery lies flat and low. **Never force the cover down on it.**
6. Slide in the rear hooks of the top cover, lower the front and add 2 screws. Tighten them gently.
7. Put the 12 keys in the thumb panel and screw on the key board, with a washer under the screw. Plug in the flat cable.
8. Close the side with the panel and the last 2 screws.

No screws go into the undersides of the main buttons. The small holes there are spare: if a button doesn't reach its switch, a small + screw in the hole makes it a little longer.

Key order, from the rear of the mouse to the front. Every key is different, so don't mix them up:

| Row | Keys |
|---|---|
| Top | 1, 2, 3, 4 |
| Middle | 5, 6, 7, 8 |
| Bottom | 9, 10, 11, 12 |

## Safety

- Don't crush, pierce or bend the lithium battery, and don't use it if it's swollen or damaged.
- Opening the mouse may void its warranty.
- Have someone who knows electronics and batteries check your build before you use it. You build this at your own risk.

## Contributing

Printed one? Open an issue with a photo, your weight and how the keys and the wheel fitted. Fixes and remixes are welcome.

---

Fan project, not affiliated with or endorsed by SteelSeries. SteelSeries and Aerox are trademarks of their owner.
