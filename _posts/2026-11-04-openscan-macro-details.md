---
title: "OpenScan Macro: DIY kit + assembly documentation"
date: "2026-11-04T10:00:00+02:00"
author: "Thomas Megel"
description: "Release of the OpenScan Macro DIY kit + detailed design and assembly documentation"
categories:
  - "Tutorials"
tags:
  - "openscan"
  - "macro"
  - "add-on"
  - "open-source-hardware"
image:
  path: "/assets/img/posts/2026-11-04-openscan-macro-details/0H-OS-Macro-DIY.jpg"
  alt: "OpenScan Macro Add-on manual"
---

## Design choices and the new DIY Macro Kit
One of the main challenges is the balance between manufacturability (on a small scale) vs individual reproducability. 
I try to use available materials and tools, but at the same time, I have to make sure that we can manufacture the parts
in house. [We have released a DIY version of the Macro Add-On at OpenScan.eu](https://openscan.eu/products/diy-macro-add-on-for-mini-classic), which contains the essential parts 
while giving you the maximum flexibility to use the cross-polarizer ring light with your setup (thinking of smartphones
and maybe even DSLRs)

This is a detailed design documentation of all details that went into the Macro Add-on. I cover the printing settings, 
design quirks done for better manufacturability and document the assembly of the unit. 

I hope that this helps explain some of the design choices I had to make along the way.
I am always open for improvements, so feel free to share your thoughts on [Discord](https://discord.com/invite/gpaKWPpWtG) or [/r/openscan](https://www.reddit.com/r/OpenScan/)

## DIY Macro Kit

The [DIY Kit is available at OpenScan.eu for 45€ + shipping](https://openscan.eu/products/diy-macro-add-on-for-mini-classic). Shipping starts on November 12, 2026.

It includes the pre-assembled cross polarizer unit, the lens cover, the ring light PCB with 50cm cable and the M3 screws. The Apexel Ultra Macro lens and the 3D printed lens and camera adapters are not included. You can print the adapters yourself from the [files on Printables](https://www.printables.com/model/1893688-openscan-macro-add-on).

![OpenScan Macro Add-On DIY Kit](/assets/img/posts/2026-11-04-openscan-macro-details/0H-OS-Macro-DIY.jpg)

## FULL Bill of Materials (BOM)
![OpenScan Macro Add-on BOM](/assets/img/posts/2026-11-04-openscan-macro-details/01-bom.jpg)

|    | part                       | description                                                                                                                                          |
|----|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------| 
| 1* | macro ring light PCB       | A custom PCB with 16 LEDs, runs at 12V input from the pi shield                                                                                      |
| 2* | 50cm ringlight cable       | 3P JST XH                                                                                                                                            | 
| 3* | diffuser + cross polarizer | A two color print in light blocking (black) and translucent material                                                                                 |
| 4* | linear polarizer foil      | two pieces with little notches for alignment                                                                                                         | 
| 5* | Lens cover                 | optional two color print                                                                                                                             | 
| 6* | M3 screws                  | 4x M3x8 and 4x M3x12                                                                                                                                 | 
| 7  | lens adapter               | 3D printed lens adapter for the Apexel Ultra Macro                                                                                                   | 
| 8  | camera adapter + aperture  | 3D printed part for the Arducam imx519 module with tiny hole for increased DOF                                                                       | 
| -  | apexel Ultra macro lens    | 2.5x magnification lens for smartphones. [Available at Apexel store](https://www.shopapexel.com/products/100mm-ultra-macro-lens) |

\* included in the DIY kit (3+4+5 are pre-assembled)

## 3D Printing Details
The printable files and svg for the polarizer are available on [Printables](https://www.printables.com/model/1893688-openscan-macro-add-on)

### 3 - Diffuser + cross polarizer

![Diffuser - Cross section](/assets/img/posts/2026-11-04-openscan-macro-details/01-diffusor-cross-section.png)
The cross section reveals the built-in support (lighter grey). This support ring can be easily removed after printing

The yellow nodges are used to align the two pieces of linear polarizer film perpendicularly in order to achieve cross-polarization.

The pink cut-out is used for the bayonet-like lock of the lens cover.

- no support needed
- two colored PLA print (petg and other materials work fine)
- black or any non-translucent filament for the body
- white or transparent filament for the light diffuser
- the part has built-in support

Print settings:
- 0.16 layer height
- no support
- lower bridging speed and/or increase briding extrusion if needed



### 5 - Lens cover

![Lens cover](/assets/img/posts/2026-11-04-openscan-macro-details/02-lens-cover.png)

pink - nodges for bayonet locking mechanism; yellow - tiny alignment nodges


Print settings:
- two color PLA print (other materials work fine)
- 0.16 layer height
- optional in one color
- no support 


### 7 - Lens adapter

![Lens Adapter](/assets/img/posts/2026-11-04-openscan-macro-details/03-lens-adapter.png)

Print settings:
- one color PLA print (other materials work fine)
- 0.16 layer height
- no support 

### 8 - Camera adapter + aperture

[Camera Adapter + aperture](/assets/img/posts/2026-11-04-openscan-macro-details/04-camera-adapter.png)

Three different sized aperture holes (r=0.6mm, r=0.8mm and r=1mm respectively). Various cutouts for the Arducam IMX519 PCB 
to fit in snuggly.

Print settings:
- one color PLA print (other materials work fine)
- !! 0.08mm layer height for the initial 3 layers !!! (first 0.24mm)
- 0.16 layer height
- no support 

It might be necessary to round the printed hole with a tiny drill bit or needle.

## Polarizer

### 4 - Linear polarizer foil

![Polarizer Sheet](/assets/img/posts/2026-11-04-openscan-macro-details/05-polarizersheet.png)

[Download Polarizer.svg](/assets/img/posts/2026-11-04-openscan-macro-details/05-polarizer.svg)

Two pieces of [linear polarizer foil available at openscan.eu](https://openscan.eu/products/polarisationsfilterfolie) cut in the shown pattern.
- large ring goes in front of the diffuser, diameter 76,9mm
- small ring goes in front of the lens, diameter 48,2mm
- The nodges help with the alignment so that the direction of polarization is perpendicular after installation

I use a Cricut Maker 3 drag knife cutter for this operation. (I definitely wouldn't recommend getting this machine as the
software and platform is far from open-source and adjustable, but I had the machine catching dust in the corner...)

Cutting by hand can be done with an scalpel and some patience, but be aware that the polarizer film can be somewhat brittle.

## Assembly

### Camera adapter + lens adapter
![Camera Lens Adapter assembly](/assets/img/posts/2026-11-04-openscan-macro-details/0A-lens-camera-adapter.jpg)

Use two M3x8 screws (red) to fix the camera adapter onto the lens adapter. Make sure that the cutout for the camera cable (yellow arrow) 
is oriented as shown.

### Lens + Ringlight PCB

![Lens + Ringlight Assembly](/assets/img/posts/2026-11-04-openscan-macro-details/0B-lens-ringlight.jpg)

The lens and ringlight PCB fit snuggly into the adapter. The lens might need to be pressed in a bit, which is no problem due
to the metal housing.

### Linear polarizer foil --> Cross polarizer

This is the trickiest part and in the past, I just glued the polarizer onto the diffuser. This is somewhat okay when you have to do
it once, but the reliability as well as the toxic materials of the super-glue needed some better solution. Therefore, I opted
for pressing the delicate polarizer foil into some recesses and use the printed alignment nodges for the right orientation.

Use gloves for this step to not leave any finger prints on the polarizer (especially the section in front of the lens).

First, use the nodge (red arrow) for alignment and then press the foil into the recess (yellow arrow):
![polarizer on diffuser](/assets/img/posts/2026-11-04-openscan-macro-details/0C-polarizer-on-diffuser-assembly.jpg)

Second, insert the smaller piece into the bayonet-openings (red arrow) and align it using the nodge (yellow arrow).
Follow the ring shape and press the foil down:
![polarizer on lens](/assets/img/posts/2026-11-04-openscan-macro-details/0D-polarizer-on-lens-assembly.jpg)

Take a piece of spare polarizer foil and align it parallel and perpendicular to the nodges respectively. In the one
orientation the inner polarizer will let light through, while the outer portion absorbs and vise versa:
![polarizer check](/assets/img/posts/2026-11-04-openscan-macro-details/0E-cross-polarization-check.jpg)

### Final steps

Firmle press the polarizer on its outer ring onto the lens adapter (red arrows).
![polarizer on lens](/assets/img/posts/2026-11-04-openscan-macro-details/0F-polarizer-on-lens.jpg)


Align the lens cover bayonet and lock it clockwise - red or unlock counterclockwise (blue)
![lens cap - we are done](/assets/img/posts/2026-11-04-openscan-macro-details/0G-lens-cover-done.jpg)

DONE :)
