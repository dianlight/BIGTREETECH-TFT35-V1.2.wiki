# Welcome to the BIGTREETECH-TFT35-V1.2 wiki!

This is a simple todo list based on what I will insert in my TFT35-V1.2 firmware ability.   

## Mod planned and status:
1. **Busy support:** _Branch:_ busy_support

Added support for Merlin Firmware KeepAlive HOST_KEEPALIVE_FEATURE / M113. 
Don't popup dialog on processing message but display status with a simple sign or icon

* Support ` busy: processing ` Marlin Firmware report. --> Done. ( Pull Request ) [ Yellow Dot Display ]
* Use status-bar to display busy status ( Mod: 4 )

***
2. **Board SD support:** _Branch:_ <missing>

Add the ability to print from SD onboard if exists ( GCode command M2* )

* Extend fs print view with the result from M20 ( list SD files )
* New PrintingSD Menu ( or extend existing ) to display print status ( M27 ). Triggered from M27 in printing with a command for stop/start/pause based on M2* commands.

***
3. **USB Print Support / OctoPrint:** _Branch:_ <missing>

Add the ability to display printing status il the printer is printing from the other serial. 
**Background**: I have an SKR v1.3 with two serial, so I able to print from USB with TFT35 online on the second serial.

* Monitor printer status.
* Find a way to identify printing from other serial.

***
4. **Display status bar:** _Branch:_ <missing>

Modify the LCD layout to display a little status bar on top or on the bottom with useful information like x,y,z position, temp ( e0, e1, bed ), busy_indicator ( see Mod:1 )




