---
title: "macropad-v2"
github: "https://github.com/eherrpic-lgtm/macropad-v2"
description: "A small macropad with 12 keys and 2 rotary encoders to be used for media controls and useful common shortcuts"
created_at: "2026-08-15"
total_time: "16h 30m"
---

# Build Journal - 12-Key Custom Macropad

## Total Estimated Time: ~16.5 Hours

---

# July 22, 2026: Entry 1: Project Concept & Component Layout
<!-- fabricate:entry 929 -->

**Date:** ~22/7/26

- Defined project scope: A 12-key custom macropad with two rotary encoders for quick productivity shortcuts and media controls.
- Mapped out the hardware constraints and pin requirements for the microcontroller, key matrix, and encoder inputs (utilizing rotation pins A/B, bypassing encoder push-clicks).
- Selected components, switches, and keycaps for an ergonomic desktop footprint.

- <img width="1710" height="1112" alt="Macropad inspo" src="https://fabricate.hackclub-assets.com/7e53c76162afb5d8c81f262d0acb9a178f615c79ae8514c7e8b51df0bc36c3de/image-png/fc74f5db-2a93-48a5-8331-ef9e27f42c16.png" />

---

**Total time spent: 2h 30m**

# July 23, 2026: Entry 2: KiCad Schematic Design
<!-- fabricate:entry 930 -->

**Date:** ~23/7/26

- Built the schematic in KiCad including the 12-key matrix and diodes.
- Added the microcontroller symbol and assigned dedicated GPIO pins for matrix rows/columns and the rotary encoder rotation lines.
- Ran Electrical Rules Check (ERC) to verify net connections, power symbols, and pin assignments.

<img width="1004" height="578" alt="Schematic" src="https://fabricate.hackclub-assets.com/8feaf3552c97724544bfa4db2828b8e893d97bb4b9fc5341daba1f332597484c/image-png/7dd0d23e-1504-4a35-b25e-02147324a573.png" />

---

**Total time spent: 3h 30m**

# July 25, 2026: Entry 3: PCB Layout, Copper Fills & DRC
<!-- fabricate:entry 931 -->

**Date:** ~25/7/26

- Positioned the 12 key footprints on a clean grid layout with the rotary encoder in position.
- Defined the custom PCB outer contour and set up trace routing for matrix lines and ground/power.
- Added ground copper fills on top and bottom layers, along with custom silkscreen labeling.
- Ran KiCad Design Rules Check (DRC) to ensure trace clearances, drill holes, and pad dimensions met manufacturing standards.

<img width="688" height="580" alt="PCB" src="https://fabricate.hackclub-assets.com/ef4c0389a0d9f769f5f474435a0bab2c23bc35b348882979561c967e2e986462/image-png/080a7b04-9697-44f5-993b-7c3634387ff4.png" />

---

**Total time spent: 4h 30m**

# July 27, 2026: Entry 4: 3D Chassis Design in Fusion 360
<!-- fabricate:entry 932 -->

**Date:** ~27/7/26

- Designed a multi-layer sandwich-mount chassis in Fusion 360 to enclose the macropad.
- Aligned mounting holes for hardware standoffs across the top switch plate, main PCB clearance layer, and bottom plate.
- Exported DXF files for plate fabrication and double-checked tolerance clearances around the switches and rotary knob.

<img width="1822" height="1102" alt="Assembly2" src="https://fabricate.hackclub-assets.com/c112248e0ba355adff69f5cd9d4e494e27163a77def2ccff8bbc0fb471ddda37/image-png/2492cacc-3f7f-49ad-a800-0045f910cd4c.png" />
<img width="1822" height="1102" alt="Assembly1" src="https://fabricate.hackclub-assets.com/14c5dee8584cf81adbdd4a932b5c168425969e4776aa8b083782ed18e37cb655/image-png/b42cfd7b-9006-4a44-8f87-7ae33bd4f797.png" />
<img width="1822" height="1102" alt="Assembly0" src="https://fabricate.hackclub-assets.com/8c4b10a52361869e4470e85423e91a614b1fc7dbe5f6b1b8b57152c476f05b40/image-png/14155b1d-961c-4d49-a890-c0538d238454.png" />

---

**Total time spent: 3h**

# July 29, 2026: Entry 5: Firmware Setup & Final Documentation
<!-- fabricate:entry 933 -->

**Date:** ~29/7/26

- Configured the firmware matrix pins and encoder rotary mapping.
- Generated Gerber files, NC drill files, and the bill of materials (BOM).
- Organized repository files and finalized documentation for submission.

- ![Screenshot 2026-11-09 at 11 43 58](https://fabricate.hackclub-assets.com/c391f401c7d7709b45dd5c6cb5e68ef7a009568dc05a54157c35821db2fcf43a/image-png/3d84a600-5132-440f-a718-1393cd988de7.png)

**Total time spent: 1h 30m**

# November 25, 2026: Entry 6: Updated BOM and Bottom plate CAD
<!-- fabricate:entry 3896 -->

I updated the quantities and parts that I selected in the BOM to save ~€20 and changed the case to contain a hole for the port on the microcontroller whilst also rotating the microcontroller chip.

![](https://fabricate.hackclub-assets.com/ebc5d23d8ef255d273b5023f466ec716074d0dd0f48aec159c841506d335ce13/image-png/Screenshot%202026-11-25%20at%2017.03.22.png)
![](https://fabricate.hackclub-assets.com/8472c3d551f80337d0296a2e16d9a82bdd8ccc220d11b89fd08d844192bc6257/image-png/Screenshot%202026-11-25%20at%2017.09.24.png)

**Total time spent: 1h 30m**
