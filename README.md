# BitRanger
An inductive switch based tool setter for large format CNC machines. Installed on the [bitraf](https://bitraf.no/) ShopBot in Oslo, Norway. By [Jens Dyvik](https://www.dyvikdesign.com/), autumn 2026.

**Links**:
- [The .stl file for 3D printing replacement consumable probe plates](https://github.com/JensDyvik/BitRanger/blob/main/Stl/bitranger-source-file-Consuable%20plate%20for%20swapping001.stl)
- [All 3D printed parts](https://github.com/JensDyvik/BitRanger/tree/main/Stl)
- [FreeCAD source file](https://github.com/JensDyvik/BitRanger/blob/main/FreeCAD/bitranger-source-file.FCStd)

**How to use:**
- Press the **"FN"+"Z Auto Zeroing"** button on the ShopBot keypad then answer prompts from the script

![](./Images/freecad_shot.png)

**Design attributes:**
- Based on 3D printed parts
- Designed in FreeCAD
- Uses a screw sliding past an inductive switch to trigger as the machines moves the bit downwards
- Quick swap consumable probe plate that is easy to 3D print

**BOM:**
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

**Why:**
- Makes it faster to set the Z zero after a bit change
- Makes Z height more consistent when working with multiple bits
- Smaller chance of user error
- Z zero based on the height of the bed, reducing the chance of accidental milling to deep into the sacrificial layer of the machine
- If there are "screw volcanoes" on the bed the job will still cut through *(unlike if a the manual probe plate is used on top of the material resting on top of small "screw volcanoes", which gives incorrect Z height)*
- An inductive switch needs no physical contact to trigger, making the mechanism more more resistant to dust and debris compared to physical limit switches

**Tips and tricks:**
- If you need super precise pocket or engraving depths on material of unknown exact thickness: Make a shallow test job fist and measure the depth of cut from the material surface. Then run the probe script again and add or subtract the deviation from the material thickness when prompted.

**Troubleshooting:**
- The probe height is wrong: Adjust the offset value in the my_variables.sbp file on the shopbot windows computer.
- The probe plate is not level with the machine: Loosen the three M5 screws holding the probe to the mounting bracket, rotate and re-tighten.
- The probe plate is physically placed too high or low: Loosen the three M5 screws holding the probe to the mounting bracket and slide the probe up or down and re-tighten. Alternatively: update the probe plate height in CAD, reprint htre probe plate and then upload the new probe plate file to this repo.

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

**License:**
- CC BY 4.0 - https://creativecommons.org/licenses/by/4.0/


