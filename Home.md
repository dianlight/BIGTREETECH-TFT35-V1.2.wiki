# Welcome to the BIGTREETECH-TFT35-V1.2 wiki!

## Projects status:
1. **Busy support:** _Branch:_ busy_support

Added support for Merlin Firmware KeepAlive HOST_KEEPALIVE_FEATURE / M113. 
Don't popup dialog on processing message but display status with a simple sign or icon

    * Support ` busy: processing ` Marlin Firmware report. --> Done. ( Pull Request ) [ Yellow Dot Display ]

***
2. **Board SD support:** _Branch:_ <missing>

Add the ability to print from SD onboard if exists ( GCode command M2* )

    * Extend fs print view with the result from M20 ( list SD files )
    * New PrintingSD Menu ( or extend existing ) to display print status ( M27 ). Triggered from M27 in printing with command for stop / start / pause based on M2* commands.





