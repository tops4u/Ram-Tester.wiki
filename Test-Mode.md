After building there is a possiblity to check that everything is ok. After the first start or new firmware installation the EEPROM is reset to default values - depending on the programmer you use. Usually Adruino IDE will reset EEPROM to default

# How to Disable it
If you want to disable Test Mode - set all DIP Switches to ON. Reset the Board. Set all DIP Switches to OFF. Reset the Board. There you go, you will not see Test Mode until next Firmware upload. 

# How you know Test Mode is active
If this is the case the LED will lite green then red then steady green. 

# How does Test Mode work
Take a Wire at least 10cm long. Connect it to the last pin in the ZIF Socket (having the PCB so that you can read the Text it would be the uppermost on the righthand side). Check that *ALL* DIP Switches are in the OFF Position. 
With this wire you can now pass thru all contacts on the ZIP and the ZIF Socket. While touching a Pin the Red Light should also illuminate (giving the LED a yellowish light). There are two Exeptions. Pin 15 of the ZIF and PIN 20 of the ZIP (the one all to the right) - where the LED will go off. Also Pin 5 of the ZIP is Ground so nothing will happen. For all other PINs the RED LED should also illuminate while green stays ON. If this is not the case, check your soldering. To disable the Test Mode - see above.

Video on Testmode: ![YouTube](https://youtu.be/t8-MixAbiWc)