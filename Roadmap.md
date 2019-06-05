# Welcome to the BIGTREETECH-TFT35-V1.2 wiki! (dianlight fork!)


This is a simple todo list based on what I will insert in my TFT35-V1.2 firmware ability.   
## Mod done and merged to upstream:
1. :heavy_check_mark:  ![progress](http://progressed.io/bar/100 "progress") **Busy support:** _Branch:_ busy_support   

Added support for Merlin Firmware KeepAlive HOST_KEEPALIVE_FEATURE / M113. 
Don't popup dialog on processing message but display status with a simple sign or icon

- [x] Support ` busy: processing ` Marlin Firmware report. --> **Done**. (Merged in upstream repository ) [ Yellow Dot Display ]

***

## Mod planned and status:

2. :white_check_mark: ![progress](http://progressed.io/bar/38 "progress") **Board SD support:** _Branch:_ board_sd_support 

Add the ability to print from SD onboard if exists ( GCode command M2* )

- [ ] ![progress](http://progressed.io/bar/10 "progress") Add icon in Print.c to switch from Board SD and TFT SD view. 
  - [ ] draw a new icon. 
  - [ ] how insert the new icon ( how?!? )
- [x] ![progress](http://progressed.io/bar/100 "progress") Add GCode two-way command engine 
- [x] ![progress](http://progressed.io/bar/100 "progress") Extend fs print view with the result from M20 ( list SD files ) 
- [ ] ![progress](http://progressed.io/bar/80 "progress") New PrintingSD Menu ( or extend existing ) to display print status ( M27 ). Triggered from M27 in printing with a command for stop/start/pause based on M2* commands. 

***
3. :white_check_mark: **USB Print Support / OctoPrint:** _Branch:_ <missing>

Add the ability to display printing status il the printer is printing from the other serial. 

**Background**: I have an SKR v1.3 with two serial, so I able to print from USB with TFT35 online on the second serial.

- [ ] ![progress](http://progressed.io/bar/8 "progress") Marlin Firmware integration/ adapter ( in discussion ) 
- [ ] Monitor printer status. 
- [ ] Find a way to identify printing from other serial. 

***
4. :white_check_mark: **Display status bar:** _Branch:_ <missing>

Modify the LCD layout to display a little status bar on top or on the bottom with useful information like x,y,z position, temp ( e0, e1, bed ), busy_indicator 

- [ ] Mini-Icon management and reosurce. ( 24x24 ? ) 
- [ ] Define the layout and rearrange the global UI space. (UP or DOWN?) 
- [ ] Define the font for status bar. ( it seems that the bootloader font and size can be the right choose ).
- [ ] Use status-bar to display busy status ( icon or color ? )
- [ ] Add indicator from priority list:
  - [ ] E1, E2 temp
  - [ ] Bed temp
  - [ ] X,Y,Z position
  - [ ] Print %
  - [ ] Print time

***
5. :white_check_mark: **Printig UI rework:** _Branch:_ <missing>

Rework on UI for printing. I don't like it I want more information on display. 
 
- [ ] Define the layout and rearrange the UI space.
- [ ] Add indicator from priority list:
  - [ ] E1, E2 temp
  - [ ] Bed temp
  - [ ] X,Y,Z position
  - [ ] Print %
  - [ ] Print time
   
***
6. :white_check_mark: **Support for second Extrider:** _Branch:_ <missing>

Add ability to control the second extruder. 

- [ ] Button to switch from E1 and E2.
- [ ] New Icon with 2 mark based on the actual Extruder icon.

***
7. :white_check_mark: **Marlin menu display/switch:** _Branch:_ <missing>

Add to display/switch from TFT Menu to Marlin menu. 

- [ ] Check if is possible with external_ui extension
- [ ] New Icon/Menu for the switch.
- [ ] Marlin Menu rendered engine

***
8. :white_check_mark: **File Browser UI rework:** _Branch:_ <missing>

The actual FS browser is very minimal.  

- [ ] New UI. ( more file, smaller icons )
- [ ] File function ( delete / rename / move )
- [ ] Gcode view icon ( if I have memory! )
- [ ] Gcode preview







