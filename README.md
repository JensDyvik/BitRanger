# BitRanger
An inductive switch based tool setter for large format CNC machines. By Jens Dyvik, autumn 2026.

*Work in progress. Documentation in progress. Currently being tested at Bitraf in Oslo, Norway.*

**Links**:
- [The .stl file for 3D printing replacement consumable probe plates](https://github.com/JensDyvik/BitRanger/blob/main/Stl/bitranger-source-file-Consuable%20plate%20for%20swapping001.stl)
- [All 3D printed parts](https://github.com/JensDyvik/BitRanger/tree/main/Stl)
- [FreeCAD source file](https://github.com/JensDyvik/BitRanger/blob/main/FreeCAD/bitranger-source-file.FCStd)

![](./Images/freecad_shot.png)

**Design attributes:**
Based on 3D printed parts
- Designed in FreeCAD
- Uses a screw slding passed an inductive switch to trigger as the machines moves the bit downwards
- Quick swap consumable probe plate that is easy to 3D print

**BOM**
- 12mm linear rail with one lonag and one short carriage
- Inductive senor, block type
- An elastic cord
- Zip ties
- Assorted M3 screws
- M3 threaded inserts for 3D prints (CNC Kitchen standard type)
- Three M5 set screws *(for self tapping into the probe plate if fine manual leveling is needed)*
- PETG filament for 3D printing

![](./Images/bitranger_on_bitraf_shopbot.jpg)

![](./Images/bitranger_v0.2.jpg)

![](./Images/bitranger_on_bitraf_shopbot_closeup.jpg)

**Results from test round 1 *(Sept-November 2026)***
- Self tapping M3 screws fixing the rail onto a 3D printed parts came loose over time *(addressed in the design with an upgrade to CNC kitchen threaded heat inserts and switch from PLA to PETG)*
- Travel range before triggering was so long that short stickout bits could not be measured before the dust skirt hit the bed *(addressed in the design by extending the length of the rail stop piece)*
- Wear rate on the PETG probe plate seems low enough for daily use *(a softer material probe plate i kinder on the bits being probed and fast to replace by 3D printing)*

**To do:**
- Update the bed fixing part to also use threaded heat inserts and reprint in PETG *(currently self tapping M5 screws in PLA)*
- Upload the shopbot probing scripts from Ghait+GPT
- Add how to use link *(there is a guide in the bitraf dropbox)*
- Make a QR code sticker next to the probe on the machine. On for how to use documentation and one for maintenance and documentation *(this repo)*
- Write up conclusions from test round2 and adjust design if needed


