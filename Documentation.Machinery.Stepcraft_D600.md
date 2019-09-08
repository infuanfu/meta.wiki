# Stepcraft D600 Documentation
# Techniques
## Milling
![milling a wooden cookie stamp](stepcraft_milling.jpg)

- For 2.5D milling use Inkscape + jscut.org (s. below)
- If you need slanted edges / draft (as with the cookie stamp above) use an engraving bit or a steep v-bit and just run a suitably sized or ofsett milling path after having milled out the bulk of the material.

## Pen Plotting
![pen plotter setup for stepcraft cnc](stepcraft_pen_plotting.jpg)

Plotting with a pen is the easiest operation by far.
You can use several tools:

- Inkscape + gcodetools extension
    - It's a bit clunkly to use
    - Weapon of choice: gcodetools -> path to g-code
- Inkscape + Inkcut (standalone)
    - Disable overcut & knife offset

## Engraving
![engraved wooden Amazon gift card](stepcraft_engraving.jpg)

There's two major styles of engraving:

- _Regular engraving_ where every line is the same width. This is effectively hardcore pen-plotting.
    - You can effectively follow the steps for pen plotting
    - Additionally use the milling spindle and manually set a suitable speed for it
- V-bit engraving where you can have different width engraving, nice for artistic text engravings or inlay work.
    - This also requires the milling spindle
    - Generate your g-code using F-Engrave (s. below)

Neat trick to get black infill for your engraving:
- Engrave
- Pack engraving with graphite (dark gray to black) or charcoal powder (black)
- Drip cyano-acrylate glue over the packed engraving and let dry
- Sand down to remove excess glue and packing material

## Engraving w/ F-Engrave
- Download [latest version of F-Engrave](http://www.scorchworks.com/Fengrave/fengrave.html)
- Export DXF from Inkscape
- Open DXF in F-Engrave
- Main Window
    - Set 'Image Height'
    - Set 'Origin' ('Bot-Left' when in doubt)
    - Set 'V-Carve'
    - Click 'Recalculate'
- Settings -> V-Carve Settings
    - Set 'V-Bit Angle'
    - Set 'V-Bit Diameter' (3.175 mm usually)
    - Set 'Cut Depth Limit' (needs to be a negative number!)
    - Multipass Cutting
        - Set 'V-Carve Finish Pass Stock' (0.2 mm seems okay for brass)
        - Set 'V-Carbe Max Depth per Pass' (-0.5 mm worked ok for brass, can be more aggressive for wood)
    - Cleanup Operations
        - Set 'Cleanup Cut Diameter' (your endmill diameter probably 3.175 mm)
        - Set 'Cleanup Cut Step Over' (30-50% should be fine)
        - Set 'Cleanup Cut Directions' (P & X are ok)
        - Set 'V-Bit Cleanup Step' (0.8 mm is a better bet than the default 1.27 if you're using engraving bits)
        - Set 'V-Bit Cut Directions' (P & Y are ok)
    - Click 'Calculate V-Carve' (this will generate - but not safe - the actual engraving g-code)
    - Click 'Calculate Cleanup' (this will generage the cleanup g-codes)
    - Click 'Save Cleanup G-Code' (this is the rough cleanup using the endmill)
    - Click 'Save V Cleanup G-Code' (this is the fine cleanup using the V-bit)
    - Click 'Close'
- Click 'File > Save G-Code' (this will finally save the engraving code)

To execute an engraving the following steps seem to work reasonably well:

- Power on CNC
- Power on HF Spindle driver
- Home CNC
- Clamp material to engrave into CNC
- Mount V-Bit
- Touch-off V-Bit from top of material using touch-off probe
- Set suitable X/Y position
- Load V-Engrave G-Code (the one saved last in the above steps)
- Refine X/Y position
- Run G-Code
- Load V-Bit cleanup G-Code
- Run G-Code
- Switch to endmill
- Load regular cleanup G-Code
- Run G-Code

## Vinyl Cutting (Stickers & T-Shirts)
![vinyl cutter setup for Stepcraft](stepcraft_vinyl_cut.jpg)

- Create design in Inkscape
- Use Inkcut (standalone), follow steps outlined below.

## Cutting holes into silicon wafers
![Milling holes into silicon wavers](stepcraft_waver_milling.jpg)

- Use a (Dremel) diamond engraving bit
- Mill holes by running around their circumference with _very small_ step-down (0.01 mm). The key here is to go slow.
- Mill dry without coolant. If things get warm, use pressured air-cooling (attention: use breathing protection, clean up the glass/metal dust well before it abrades moving parts of the machine)


# Software
For some reason all software is shit. Here's some info to reduce frustration.

## UCCNC
We're using UCCNC on a Windows machine to control the machine.

## JSCut
[JSCut](https://jscut.org) is a neat, online Gcode generator that works quite well for simple milling and engraving tasks.
It produces a Gcode comment format that UCCNC doesn't like, so use [fixgcode.sh](https://github.com/infuanfu/gcode_massage/blob/master/fixgcode.sh) to make things work.

## Gcodetools (Inkscape plugin)
Compilcated to use but for some operations does the job good enough.
Your mileage my vary.
If you can avoid using it, avoid it.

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
    - Cutting: 1000 mm/min
    - Rapids: 2000 mmm/min
    - Party on!

## F-Engrave
[F-Engrave](http://www.scorchworks.com/Fengrave/fengrave.html) is the Linux answer to V-Carve if the answer would be nuclear.
It's clearly a tool made by an engineer for engineers that know what they're doing.

It does a good job for v-engraving!