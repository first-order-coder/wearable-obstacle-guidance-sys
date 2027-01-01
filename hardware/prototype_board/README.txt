DFRobot DFR0568 hand-solder module footprint for KiCad
===================================================

Library: Thesis_Power.pretty
Footprint: DFRobot_DFR0568_HandSolder
Full library identifier after installation:
  Thesis_Power:DFRobot_DFR0568_HandSolder

Purpose
-------
Directly solder the complete DFR0568 module to the carrier PCB using its four
edge connections. This footprint is for hand assembly. It does not drill holes
for a socket and does not provide stencil paste openings. No 3D model is included.
The library is supplied separately; the uploaded project has not been modified.

Top view, component side up, footprint orientation 0 degrees
---------------------------------------------------------
Pad 1: top left     Vo+    +3V3
Pad 2: bottom left  Vo-    GND
Pad 3: bottom right Vi-    GND
Pad 4: top right    Vi+    VBAT_SW

The two positive terminals must be on the same top edge, as in the module photo.
Follow the module's actual Vo/Vi polarity markings during assembly.

Published module dimensions
---------------------------
Body: 17.00 mm wide x 13.00 mm tall.
Upper connection row: 2.90 mm below the top edge.
Lower connection row: 2.48 mm above the bottom edge.
Connection-row separation: 7.62 mm.
Module maximum height: 4.20 mm.
Manufacturer drawing source, section 4.1 on PDF page 2:
https://www.dfrobot.com.cn/images/upload/File/20180711182946czzxbi.pdf
The manual covers the DM13B family; page 3 lists DM13B-3.3 and states compatible
pin dimensions for the family variants. DFRobot's product page identifies DM13B
and DM14 as DFR0568 production codes:
https://www.dfrobot.com/product-1765.html

Custom land-pattern choices
---------------------------
This is a proposed carrier land pattern, not a manufacturer-recommended land
pattern. It has not been physically assembled or loaded in native KiCad here.

Origin: body centre.
Pad centres (millimetres):
  1: X -7.75, Y -3.60
  2: X -7.75, Y +4.02
  3: X +7.75, Y +4.02
  4: X +7.75, Y -3.60
Each land is 4.50 mm wide x 3.00 mm tall.
These pad centres describe the enlarged carrier lands, NOT the module's holes.
Each land extends 1.50 mm beyond the corresponding module side and 3.00 mm
under the module from that edge. This exposes copper for hand soldering.
Do not use the 15.50 mm pad-centre separation as a header-hole spacing.
The manufacturer drawing does not explicitly dimension horizontal hole pitch.
Pad 1 is rectangular; the others have slightly rounded corners.
Courtyard: 21.00 mm x 14.00 mm.

Rule areas
----------
F.Cu copper pours and vias are excluded beneath the 17 x 13 mm body.
F.Cu tracks are excluded from the central 10.5 x 13 mm portion, leaving side
corridors to route into the pads. Pads remain allowed. B.Cu is unaffected, so
the existing back ground plane can continue beneath the module.

Installation in KiCad
---------------------
1. Extract the ZIP into your project folder. Keep Thesis_Power.pretty intact.
2. Open PCB Editor > Preferences > Manage Footprint Libraries.
3. Choose Project Specific Libraries.
4. Use Add existing library (folder icon) and select Thesis_Power.pretty.
5. Confirm that its nickname is Thesis_Power, then save/OK.
6. In Schematic Editor, open J20 properties and select this footprint:
   Thesis_Power:DFRobot_DFR0568_HandSolder
7. Save the schematic and update PCB from schematic (F8 in PCB Editor).
8. Initially place the module footprint outside the board and inspect its pads.
   Board placement and routing follow after checking the import.

Verification before fabrication
-------------------------------
Open the footprint in KiCad, confirm pad numbers and polarity, and run DRC after
placement/routing/refilling. Print at 1:1 and overlay the actual module to confirm
that the four metal edge connections overlap the carrier lands with exposed
soldering area. The image and footprint geometry have been checked numerically;
physical fit and electrical operation remain to be verified on actual hardware.
