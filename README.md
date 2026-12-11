# PloXY R2

![Ploxy R2](https://github.com/user-attachments/assets/7dccb695-88ab-4631-8b25-c688c0278442)

PloXY is a high speed CoreXY pen plotter running Klipper. It uses the [Monolith Gantry](https://github.com/CloakedWayne/Monolith_Gantry_V2-VT) together with the Linemaker toolhead.

## Features

- CoreXY motion on the Monolith Gantry, controlled by Klipper
- Linemaker toolhead: fits most markers and pencils, and is a bit overengineered
- Modular mount, so you can mount any tool you want

## What is in this repo

| Part | Where |
|------|-------|
| Linemaker toolhead | CAD in this repo |
| Klipper config | [`klipper/printer.cfg`](klipper/printer.cfg) |
| Gantry, frame, motion system | [Monolith Gantry V2](https://github.com/CloakedWayne/Monolith_Gantry_V2-VT) by CloakedWayne, in its own repo |

## Linemaker toolhead

![Linemaker R2](https://github.com/user-attachments/assets/67a3ba45-47fd-42b8-92ec-b40f1be092a1)

Linemaker R2 holds the pen and lifts it off the paper. It fits most markers and pencils, and the modular mount takes other tools too. I also have a vinyl cutter for it. The files are free to modify for your own needs.

- Automatic probing
- LED lighting on the marker
- Spring-loaded pen holder, so the pressure on the sheet stays equal and markers don't get destroyed
- Umbilical for clean cable management
- Manual tool change (automatic may come later)

## CAD

- Toolhead: the Linemaker R2 assembly is in `Linemaker [R2]/CAD` as `LineMaker R2.step`. The screws, bearings and motor are modelled in it, so it also works as a parts reference
- Frame: use the [PloXY Frame and Rails Configurator](https://docs.google.com/spreadsheets/d/1zfTx3KkC8WE_GWpyDEvbDlqu0TwG5SMaH8YICamYOzs/) to work out the size of the frame and rails you need. The frame, its parts list and CAD come from the [Monolith Gantry](https://github.com/CloakedWayne/Monolith_Gantry_V2-VT) repo

TODO: add printable STLs for R2, with print settings and material.

## Electronics and Klipper

- Controller: BTT Pico
- Sensorless homing on X and Y
- The Z axis is on the toolhead and moves the pen up and down. When the pen presses on the plate it breaks a contact, and that is how the plotter senses the plate. This is used for homing Z and for the bed mesh
- Lighting: a logo with an LED in it on the toolhead
- Config: [`klipper/printer.cfg`](klipper/printer.cfg). It needs the [klipper-led_effect](https://github.com/julianschill/klipper-led_effect) plugin
- Macros:
  - `PEN_UP` and `PEN_DOWN` lift and lower the pen with Z. `M05` and `M03` call them, so G-code made for laser or spindle plotters works
  - `START_PRINT` homes if needed, `END_PRINT` and `CANCEL_PRINT` lift the pen and park in the corner
  - `PAUSE` and `RESUME` remember the position and whether the pen was down
  - `SWAP_STYLUS` walks you through changing the pen with prompts in the web interface
  - `SET_ZERO_POSITION` sets the current X and Y position as 0,0 and then homes Z
  - `MESH_WORKPIECE` meshes only the area between two points you jog to, so the mesh matches the paper

## Credits

- [Monolith Gantry V2](https://github.com/CloakedWayne/Monolith_Gantry_V2-VT) by CloakedWayne

## License

The files in this repo are licensed under [CC BY-NC-SA 4.0](LICENSE), the same license as the Monolith Gantry. You can build it, modify it and share it, as long as you give credit, share your changes under the same license, and don't sell it.

## Older versions

The first Linemaker, R1, is kept in `LineMaker [R1] (OLD)` for reference (`LineMaker.step` and `LineMaker.f3d`).

![Linemaker R1](images/toolhead.png)
