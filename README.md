# 3D-printed case for the Icepi Zero 45F on the MiSTle Icepi carrier

Version 1.4

A two-part snap-fit case for the [Icepi Zero](https://github.com/cheyao/icepi-zero) mounted on the
[MiSTle Icepi carrier](https://github.com/MiSTle-Dev/Boards/tree/main/icepi_carrier).
About 49 x 95 x 26 mm.

This is an unofficial case. It is not made or endorsed by the MiSTle or Icepi Zero projects.

![The finished case](photos/finished.jpg)

![Renders](photos/preview.png)

## Photos of test prints

These show earlier prints, so small details differ from the current files.

| | |
|---|---|
| ![USB-C and HDMI side](photos/port-side.jpg) | ![USB and HDMI connector](photos/usb-hdmi-side.jpg) |
| ![Board in the lid](photos/board-in-lid.jpg) | ![Inside of the lid with an M3 insert](photos/lid-inside.jpg) |

## What you need

- `stl/icepi45f_lid.stl` and `stl/icepi45f_base.stl`
- The Icepi Zero on its carrier, with its three M2.5 nuts
- Optional: 2 x M3 brass heat-set insert and 2 x M3 countersunk screw. M3x12 is what we use;
  8 mm also fits, but check that it really grips the insert.

STEP files are in `cad/` if you want to change something.

## Printing

- Print the lid with its top face on the bed, and the base flat on its bottom.
- The parts are designed to print without supports.
- The clips are thin springy tongues, so check them after printing and handle them with care.

## Assembly

1. Optional: melt the two M3 inserts into the posts at the back end of the lid (hole 4.1 mm, 6 mm deep).
2. Leave the three M2.5 nuts on the carrier. They sink into the three studs of the base.
3. Put the board on the base.
4. Press the lid straight down until all four clips click (two at each end).
5. Optional: fit the two M3 screws from below.
6. Insert the microSD card after closing the case.

![Inside of lid and base](photos/inside.png)

## Using it

- To open, remove the screws if fitted and pull the lid straight up.
- The two holes on top are over the Icepi buttons; press them with a pen.
- A small scoop above and below the microSD slot gives your nails room to pull the card out.
- To reach the RP2350 boot (DFU) button, open the case.

## Status

The case has been printed several times and improved from those prints. Version 1.3 introduced smaller
microSD scoops; that change has not been test-printed yet.

The nut size is assumed to be M2.5, and the relief in the base for the solder tails under the
carrier is based on an estimated position. Please check the fit with your own board.
