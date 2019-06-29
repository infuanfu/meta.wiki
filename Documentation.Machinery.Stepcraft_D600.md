# Stepcraft D600 Documentation
# Techniques
## Cutting holes into wafers
to-be-documented

# Software
For some reason all software is shit. Here's some info to reduce frustration.

## UCCNC
We're using UCCNC on a Windows machine to control the machine.

## JSCut
[JSCut](https://jscut.org) is a neat, online Gcode generator that works quite well for simple milling and engraving tasks.
It produces a Gcode comment format that UCCNC doesn't like, so use [fixgcode.sh](https://github.com/infuanfu/gcode_massage/blob/master/fixgcode.sh) to make things work.

## Inkcut (Inkscape plugin)
Stay away, it's broken :(

## Inkcut (standalone)
[Inkcut](https://codelv.com/projects/inkcut/) works okay, produces the necessary paths to use for drag knives that consider offset but otherwise has quite a number of shortcomings.
To fix the Gcode it produces use [fixgcode_inkcut.sh](https://github.com/infuanfu/gcode_massage/blob/master/fixgcode_inkcut.sh) to make things work.

### Configuration and Usage

- Device > Setup...
    - Generic > Driver: Inkcut Generic Driver
    - Connection > Type: Save to file
    - Protocol > Language: G-Code
    - Filters > Blade offset: 0.25 mm / 45 degrees
    - Filters > Overcut: 0.5 mm
- Generate Gcode
    - Load SVG (everything converted to paths, no fonts etc)
    - Place drawing in lower-left corner (this will be x/y zero)
    - Device > Send to Device > Start
    - Convert generated ```.gcode``` file using ```fixgcode_inkcut.sh```
    - Upload to ```infuanfu@tesla:stepcraft/```
- Configure CNC
    - Use green cutting mat fixed to bed using the cross-bars (screws tightened lightly by hand)
    - [Adjust the drag-knife](https://www.youtube.com/watch?v=wGN2m_89P5I)
    - Touch off the drag-knife to z-zero at cutting mat hight (make sure to not touch the knife tip, only the white teflon bit)
    - Party on!

![vinyl cutter setup for Stepcraft](stepcraft_vinyl_cut.jpg)

## F-Engrave
[F-Engrave](http://www.scorchworks.com/Fengrave/fengrave.html) is the Linux answer to V-Carve if the answer would be nuclear.
It's clearly a tool made by an engineer for engineers that know what they're doing.

It does a good job for v-engraving!