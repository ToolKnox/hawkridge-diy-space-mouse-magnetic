# DIY Magnetic Space Mouse for Fusion 360 with QT Py RP2040

![Photo of the finished DIY space mouse: a round printed knob on a weighted printed base with two buttons, on a desk](images/cover.jpg)

A desk knob for 3D CAD that you print and build yourself. Six small magnets sit on a spring-mounted stem above a TLV493D 3-axis magnetometer. When you push or tilt the knob, an Adafruit QT Py RP2040 reads the magnetic field and sends mouse and keyboard input to orbit and pan the view in Fusion 360. Two buttons on the base jump to the home view and fit the model to the screen. Steel balls inside the base give it weight, and 24 M2.5 heat-set inserts hold the parts together. Optional LED sequins light the knob from below.

Remix of [DIY Space Mouse for Fusion 360 Using Magnets](https://www.instructables.com/DIY-Space-Mouse-for-Fusion-360-Using-Magnets/) by Salim Benbouziyane, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The sketch `diy-spacemouse.ino` that section 1 opens is in `source/upstream/github/Code/`, and the Fusion 360 add-in `Send Home` from section 12 is in `source/upstream/github/Code/Fusion360 Add-in/`. The 8 print files are in `print-files/`. Hawkridge compiled the sketch unchanged with the board package and libraries listed in section 1; it has not been run on a physical build by Hawkridge.

This is a desk knob for 3D CAD. Six small magnets sit in a ring on a stem that is held by three compression springs and three extension springs. Below the stem, a TLV493D 3-axis magnetometer measures the magnetic field. When you push the knob sideways or press it down, the field changes, and an Adafruit QT Py RP2040 turns that into mouse and keyboard input over USB:

- push the knob sideways: **orbit** (middle mouse button + Shift + movement),
- push it sideways while pressing it down: **pan** (middle mouse button + movement),
- left button: **home view** (sends Cmd+Shift+H, which a small Fusion 360 add-in maps to Home View),
- right button: **fit to view** (double middle click).

The device works with any program, but the button combinations are made for Fusion 360.

### What you need

- Every part in the Bill of Material.
- A 3D printer and PLA. The knob and the three stem parts print at 100 % infill.
- A soldering iron with a heat-set insert tip for M2.5, thin solder, a wire stripper, flush cutters and a 2 mm hex driver.
- Two-part epoxy, in case the inserts sit loose in their holes (section 2).
- A computer with the Arduino IDE 2 and Fusion 360, and a USB-C data cable.
- About 100 g of 4.5 mm steel balls as ballast for the base.

The sketch is written for the **Adafruit QT Py RP2040**: it reads the sensor on the board's STEMMA QT port (the second I2C bus, `Wire1`), and the base has a pocket shaped for this board. Another RP2040 board will not fit or run without changes.

### 1. Set up the Arduino IDE and test the electronics first

Test the board and sensor on the desk before you print and assemble anything.

1. In the Arduino IDE open **File > Preferences** and add this URL to **Additional boards manager URLs**: `https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json`
2. In **Boards Manager** install **Raspberry Pi Pico/RP2040/RP2350** by Earle F. Philhower, III.
3. Select the board **Tools > Board > Raspberry Pi Pico/RP2040 > Adafruit QT Py RP2040**.
4. Set **Tools > USB Stack > Adafruit TinyUSB**. The sketch does not compile with the default "Pico SDK" stack.
5. Install the libraries:
   - From the Library Manager: **OneButton** (Matthias Hertel), **SimpleKalmanFilter** (Denys Sene) and **Adafruit TinyUSB Library**.
   - From ZIP files (**Sketch > Include Library > Add .ZIP Library**), because these two are no longer in the Library Manager:
     - **TLV493D-A1B6** by Infineon, release v1.0.4: https://github.com/Infineon/TLV493D-A1B6-3DMagnetic-Sensor/releases/tag/v1.0.4 (it provides `Tlv493d.h`; Infineon has archived it in favour of a newer library, but this version still works with the sketch),
     - **TinyUSB Mouse and Keyboard** by Chris Young: https://github.com/cyborg5/TinyUSB_Mouse_and_Keyboard (download the repository as a ZIP).
6. Open `diy-spacemouse.ino` from this repository (folder `source/upstream/github/Code`).
7. Connect the TLV493D board to the QT Py's STEMMA QT socket with the 100 mm STEMMA QT cable.
8. Hold the **BOOT** button on the QT Py while you plug in the USB-C cable, then upload the sketch.
9. Open the Serial Monitor at 9600 baud. Unplug and replug the QT Py without touching the sensor. For a few seconds it prints dots while it measures the resting field (300 samples), then three offset values, then a stream of `x,y,z` values.
10. Hold a magnet above the sensor and move it. The numbers should change, and the mouse pointer should move while the middle button is held.

Keep the knob or magnet still every time you plug the device in: the sketch measures its centre position at power-up.

### 2. Print the parts

| Part | Infill | Notes |
|---|---|---|
| Knob | 100 % | Solid, for weight and strength. |
| Stem_top, Stem_middle, Stem_bottom | 100 % | Solid. Stem_top holds the six magnets. |
| Base_top | normal | Check the fit with Base_bottom before you set inserts. |
| Base_middle_plate | normal | |
| Base_bottom | 5 % grid, 3-4 walls | Pause the print at about layer 64 and fill the hollow with steel balls (see below). |
| Buttons | normal | Print **two**. |

**Ballast pause:** slice Base_bottom with a 5 % grid infill and 3 to 4 walls, and add a pause at about layer 64 (check in the slicer preview that this is just below the closed top). When the printer pauses, pour 4.5 mm steel balls into the infill cells until they are level, then resume. The weight stops the springs from sliding the base around the desk.

The 4.5 mm insert holes were sized for the original designer's tapered M2.5 insert of about 4.4 mm outside diameter. The inserts in the Bill of Material are M2.5 x 4 mm with a 4 mm outside diameter, the largest common M2.5 size, so expect them to sit loose. Test one insert first. If it does not grip after heating, set every insert with a small drop of two-part epoxy around its knurl, flush with the surface, and let the epoxy cure fully before you fit any screw. Also check that Base_top fits on Base_bottom before you set inserts.

### 3. Finishing (optional)

For a smooth knob: sand the layer lines, spray filler primer, sand again with finer grit, paint, and finish with a matte clear coat. Let every coat cure fully before you set the inserts, because the heat of the iron marks fresh paint.

### 4. Set the heat-set inserts

Set the 24 **M2.5 inserts** in all the insert holes of the knob, the stem parts and the base parts (the larger 4.5 mm holes; the 2.9 mm holes are screw clearance holes). Use the insert tip at about 220 C for PLA, keep each insert vertical and stop when it is flush.

### 5. Fit the magnets

Press the six **6 x 2 mm magnets** into the ring of slots in **Stem_top**. If they are loose, fix them with a drop of glue. Keep all six with the same pole facing up: stack them on top of each other first and take them off the stack one by one in the same orientation.

### 6. Build the spring stem

1. Put the three **compression springs** into their holes in Stem_top and Stem_middle.
2. Press Stem_top and Stem_middle together, and while you hold them, hook the three **extension springs** between them on the three sides. Each spring end is held by an **M2.5 x 3** screw (six screws).
3. Put the whole stem into the knob from below and fix it with three **M2.5 x 5** screws. You reach them through the three larger holes in Stem_middle.

### 7. Fit the sensor and the LEDs

1. (Optional) Glue the three **LED sequins** to the sides of **Stem_bottom** and wire them together in parallel: all + pads together, all - pads together. Keep the wires and LEDs clear of the four screw holes and of the lip on Base_bottom.
2. Plug the STEMMA QT cable into the TLV493D board and place the board in Stem_bottom.
3. Fix Stem_bottom with the sensor inside the knob assembly with four **M2.5 x 8** screws.

### 8. Wire the buttons

Solder thin (28-30 AWG) wires to both **6 x 6 mm push buttons**. One wire is shared: it connects one pin of each button and goes to GND. Measure its length so it fits the channel around the middle opening.

Put the two printed button caps into their slots in Base_top with the thicker part up, then the switches. Lay Base_middle_plate on top, pass the five wires (three from the buttons, two from the LEDs) through its opening, and fix the plate with four **M2.5 x 3** screws.

### 9. Wiring table

Solder the five wires to the pads on the QT Py RP2040, on the underside and as far from the board edges as you can, so the board still sits flat in its pocket.

| Wire | QT Py RP2040 pad | Sketch |
|---|---|---|
| Home button | A2 (GPIO27) | `button1`, home view |
| Fit button | SDA (GPIO24) | `button2`, fit to view |
| Shared button wire | GND | buttons switch to ground (internal pull-ups) |
| LED + | 3V | LEDs are always on |
| LED - | GND | |
| TLV493D sensor | STEMMA QT socket | 100 mm STEMMA QT cable (`Wire1`) |

The SDA pad on the edge of the board is used here as a plain button input; the sensor does not use it, because it talks on the separate STEMMA QT bus.

Tuck the slack wire into the opening and press the QT Py into its slot with the USB-C socket facing the cable opening.

### 10. Final assembly

1. Place Base_bottom and fix it to the stem with three **M2.5 x 8** screws.
2. Fix it to the rest of the body with four **M2.5 x 12** screws.
3. Stick the four **rubber feet** under the base.

### 11. Tune the movement

Plug the device in (knob untouched), open the Serial Monitor at 9600 baud and move the knob to its limits.

These values at the top of the sketch control the feel:

| Setting | Default | What it does |
|---|---|---|
| `xyThreshold` | 0.4 | Dead zone around the centre. Raise it if the view drifts when you do not touch the knob. |
| `magRange` | 3 | Largest x/y value you reach at full tilt. Set it to about what the Serial Monitor shows at the limits. |
| `sensivity` | 8 | Multiplies `magRange` for the input range. Lower values make the view move faster. |
| `calSamples` | 300 | Samples for the centre measurement at power-up. |

If the view moves the wrong way on one axis, swap the sign of that value in the sketch (or turn the sensor board 180 degrees). Upload again after each change.

### 12. Set up the Fusion 360 home-view add-in

Fusion 360 has no built-in shortcut for Home View, so the original designer wrote a small add-in.

1. In Fusion 360 open **Utilities > Add-Ins > Scripts and Add-Ins** and the **Add-Ins** tab.
2. Click the green plus next to **My Add-Ins** and select the folder `Send Home` from this repository (folder `source/upstream/github/Code/Fusion360 Add-in`).
3. Turn on **Run on Startup** and click **Run**. A new command, **Send To Home View**, appears under Add-Ins.
4. Click the three dots next to it, choose **Change Keyboard Shortcut** and press **Cmd+Shift+H**, the combination the home button sends.

On Windows the sketch sends the Windows key instead of Cmd (`KEY_LEFT_GUI` in `goHome()`). If Fusion 360 does not accept that combination as a shortcut, change `KEY_LEFT_GUI` to `KEY_LEFT_CTRL` in the sketch, upload again and assign Ctrl+Shift+H.

### Troubleshooting

| Problem | Check |
|---|---|
| Sketch does not compile: `Mouse` or `Keyboard` not declared | Tools > USB Stack must be Adafruit TinyUSB; install the TinyUSB Mouse and Keyboard ZIP. |
| `Tlv493d.h: No such file` | Install the TLV493D-A1B6 v1.0.4 ZIP (section 1). |
| Board does not appear for upload | Hold BOOT while you plug it in; use a data cable. |
| No numbers change | STEMMA QT cable not seated; sensor faces away from the magnets. |
| View drifts on its own | Knob was touched at power-up (replug it untouched), or raise `xyThreshold`. |
| Knob does not return to centre | Extension springs unhooked or compression springs missing. |
| Base slides on the desk | Not enough ballast in Base_bottom; add rubber feet. |
| Home button does nothing | The Fusion 360 add-in is not running, or the shortcut differs from the one the sketch sends. |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-diy-space-mouse-magnetic/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=diy-space-mouse-magnetic)
- [Bill of Material (PDF)](docs/DIY%20Magnetic%20Space%20Mouse%20for%20Fusion%20360%20with%20QT%20Py%20RP2040%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/DIY%20Magnetic%20Space%20Mouse%20for%20Fusion%20360%20with%20QT%20Py%20RP2040%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 8 print files (STL) this build uses: knob, the three stem parts, base top, middle plate and bottom, and the button caps, unchanged from the original.
- `source/upstream/github/` - the author's GitHub repository sb-ocr/diy-spacemouse at commit 202f05a: the sketch and the Fusion 360 add-in in `Code/`, the STL files and a STEP assembly in `CAD/`, the author's parts lists in `BOM/`, the wiring diagram in `Resources/` and the repository `LICENSE`.
- `source/upstream/files/` and `source/upstream/images/` - the files attached to the original Instructable (`Instructable, published 2023-06-28; GitHub sb-ocr/diy-spacemouse @ 202f05a`): the 8 STL files and the wiring diagram, and the author's step photos.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Salim Benbouziyane, DIY Space Mouse for Fusion 360 Using Magnets - https://www.instructables.com/DIY-Space-Mouse-for-Fusion-360-Using-Magnets/ (Instructable `Instructable, published 2023-06-28; GitHub sb-ocr/diy-spacemouse @ 202f05a`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files and photos were published by Salim Benbouziyane under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`); the author's GitHub repository with the sketch, the Fusion 360 add-in and the CAD files carries the same licence (its `LICENSE` file is kept in `source/upstream/github/`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms.

Changes in this repository: a new build guide (board package and libraries first, a serial bench test, print settings with the ballast pause, insert and spring assembly order, inserts set in epoxy where they sit loose, a wiring table from the diagram, tuning the dead zone and range, the Fusion 360 home-view add-in and troubleshooting) and a Bill of Material with US-available parts and one row per screw length and spring. Print files, sketch and add-in unchanged.
