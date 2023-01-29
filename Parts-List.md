## Main Components and Mounting
- NUC-1701-C panels - 6 panels
  - [Front](https://github.com/parmstro/NUCLabv3/blob/main/CaseDrawings/NUCLabv3_Case_Front.dwg)
  - [Back](https://github.com/parmstro/NUCLabv3/blob/main/CaseDrawings/NUCLabv3_Case_Back.dwg)
  - [SideA](https://github.com/parmstro/NUCLabv3/blob/main/CaseDrawings/NUCLabv3_Case_SideA.dwg)
  - [SideB](https://github.com/parmstro/NUCLabv3/blob/main/CaseDrawings/NUCLabv3_Case_SideB.dwg)
  - [Top](https://github.com/parmstro/NUCLabv3/blob/main/CaseDrawings/NUCLabv3_Case_Top.dwg)
  - [Bottom](https://github.com/parmstro/NUCLabv3/blob/main/CaseDrawings/NUCLabv3_Case_Bottom.dwg)

- 14 Intel NUC Standard Motherboards - see [Mechanical Drawings for Intel NUC](https://www.intel.ca/content/www/ca/en/support/articles/000006820/intel-nuc.html)
  - Appropriate additional components - supported RAM and SSD at minimum
  - NOTE: 2 of the mounting holes on the motherboards are smaller than the others. I normally just enlarge these using the drill press for the 8-32 nylon offsets. Live on the edge...

- 1 Power Supply
  - Recommended: Cooler Master MPY-750V-AGBAG-US V2 Gold 750W 80+Gold Full Modular 
  - This PS has 5 SATA Power outlets to deliver 4 to the distribution board + 1 for Fans

- 1 Custom Power Distribution Board
  - You make this or have it made. Use the [New Power Distribution Board Drawing](https://github.com/parmstro/NUCLabv3/blob/main/CircuitBoards/NewPowerBoardwPositioningHoles.fzz). Aisler will make these. 

- 1 Gb Ethernet Switch 12V
  - Mounting Holes on Side A are for D-Link DGS-1016C v.B1 Gigabit Ethernet Switch (case removed)
  - This switch has the right size and the right power for the job. It works. Nothing special.

- 8 Mounting Blocks
  - Recommended: [TAP Plastics](https://www.tapplastics.com/product/plastics/acrylic-shapes/cast_acrylic_cubes/136) 3/4" cast acrylic cubes
  - After lots of looking and discussions, the best that I came up with was to get these cubes and make my own mounting blocks. I have a drill press and tap and die set. I drilled the cubes on three adjacent faces and tapped them for the 8-32 cap head screws for mounting.
  - If you don't want to tap the holes, use these:
    -  Tri-Star Industries, Inc. / 832X250C (Digi-Key 2254-832X250C-ND) C SERIES, 8-32 THREADED INSERTS, BRASS

- #8-32 UNC x 5/8" hex socket button head cap screw black
  - Recommended: SPAENAUR 363-436 #8-32 UNC x 5/8" - 50 Pack (requires 2 packs)
  - All connections and components use these screws - PS holes, etc. have been tapped to fit
  - I like these because the are low profile but raise the chassis off surfaces to prevent scratching. You a can also find the little plastic inserts for the hex head if you want to prevent the screws from scratch the surface you set the chassis on. 

- Nylon Standoffs
  - to support all components you will need 
     - 16x  35mm standoff M-F    - (DigiKey 36-4837-ND) These go between the NUCs and the chassis sides
     -  8x  38.5mm standoff F-F  - (DigiKey 1772-3293-ND) These go between the 1st and 2nd NUC in each stack
     - 40x  38.5mm standoff M-F  - (DigiKey 36-4838-ND)  These go between the rest of the NUCs in each stack
     -  8x  13mm standoff F-F   - (DigiKey ) These mount the network switch and the power distribution board

     - If you intend to install external SSD drives, the holes are positioned to support standard 2.5 inch format ssd
       - 4x 50.8mm standoff M-F  - (DigiKey 36-4841-ND) Cross-drilled at 3.2mm for M3 harddrive screw at 16mm o.c. Fits 3 drives per length. 20x  Standoffs will supply 1 drive per system

- RJ-45 PassThrough: 
    - Kycon, Inc. GM67X-S-88
    - IP67 MODJACK 8P8C SHIELD BLK (Digi-Key 2092-GM67X-S-88-ND)
    - These are expensive - $22.00 each, 2 per chassis

## Fans

- 4x 120mm Computer Fans
    - I choose 2 blue for the bottom and configured them to blow air into the chassis and 2 Red for the top, they blow hot air out of the chassis. 
    - This build uses some cheap UpHere fans. Frankly with the minimal heat that these things generate, I haven't seen a problem. Not like we are bitcoin mining or anything. You can go straight up clear or black for a less flashy case. Use whatever 120s spin your propeller. :-) Having the right power connectors is nice. These ones fit the PS and then tuck nicely away on the side.

## Power switches
- XMSJSIY Chassis Switch Host Metal Button, Computer Host Switch Cable PC Case LED Power Button 60cm - 1pcs (12mm)
  Amazon ASIN ‏ : ‎ B0986TCG4Z


## Cabling Components

- 16 x Cat6 Network Cables
  - I made mine custom, it's simple. Or you can try to buy them. Custom gives a better internal look. 

- Power cabling
   - Molex Microfit 3.0 43025 4POS 3.00MM (Manufacturer Part: 0430250400)
   - CONN RCPT HSG 4POS 3.00MM - (Digi-Key WM1784-ND) 
     - You will need a minimum of 30 of these for the cable from the distribution board to the NUC + Network Powering any other 12V. Good break point when you order 100. I am building multiple systems though.

   - Molex Microfit 3.0 18 AWG Crimp Gold Contact Connector (Manufacturer Part: 0430300039)
   - MICROFIT 3.0 F CRP TERM CHN 15AU  (Digi-Key 900-0430300039TR-ND - Tape & Reel (TR) OR  900-0430300039CT-ND - Cut Tape (CT))
     - Depending on your proficiency at crimping, get lots. Get a good crimping tool (WM17552-ND) or decide to solder them anyway.

   - Molex Micro-Fit 3.0 43045 through hole 3.0mm 4 position header (Manufacturers Part: 0430450413)
   - CONN HEADER VERT 4POS 3MM (Digi-Key WM2649-ND)
     - This is the Power distribution board header for the NUCs. The board requires 24 of them.

   - Cvilux USA CP35 10pos connector - fits PS 
      - You need to create a jumper for the PS so that it thinks it is plugged into a motherboard. Otherwise, no juice.

   - Molex Mini-Fit Jr 5-position connector  (Manufacturer Part: 0469940512)
   - CONN RCPT HSG 5POS 4.20MM (Digi-Key WM23322-ND)
     - Use these to create custom length power cables. Both ends with new power distribution board.
   
   - Molex Mini-Fit Jr 5-position through hole header 4.2mm (Manufacturers Part: 0039302052)
   - CONN HEADER VERT 5POS 4.2MM (Digi-Key WM12738-ND)
     - Header for power distribution board. The board requires 4 of them.

   - Techflex Insultherm Tru-Fit expandable sleeving, Red (Manufacturers Part: FGLG.12RD250)
   - EXPAND SLEEVE 0.085" X 250' RED (Digi-Key 1030-FGLG.12RD250-ND)
     - This is great stuff for custom wrap on your power cables. Really holds its shape, doesn't fray and works very well with standard cabling combs (LINKUP). I created a cable fish for pulling finished wires through the sheathing. Digi-Key only has black, natural and red though. 

   - Good quality 18 AWG wire

   - SSD Cables - Intel NUC SSD Internal 22 Pin SATA Replacement Cable Harness 18 Inch (Amazon.ca)
     Micro SATA Cables (Manufacturers Part: INTL-1273-18IN)
