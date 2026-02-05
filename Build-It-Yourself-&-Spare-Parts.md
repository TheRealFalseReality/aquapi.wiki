# Assemble the AquaPi from Parts
Go to my website for a quick guide and links to parts that I use.   
### [**DIY Guide & Parts List**](https://www.capitalcityaquatics.com/aquapi-diy)

# Programming the EZO Pumps
[Documentation](https://files.atlas-scientific.com/EZO_PMP_Datasheet.pdf)
> [!NOTE]
>- This needed to change the pumps from their default settings to be used for AquaPi. By default, the pumps address is `103` and needs to be changed if you want to use multiple pumps. The colors reference are really arbitrary and represent the ones used with the AquaPi by default, but you can use whatever settings you want, regardless of the pumps color.

1. Set the pump in I2C mode. There are pins on the AquaPi board to do this, but the pins are blocked on the Rev. 2 board but the USB panel mount cable. Use these [Instructions](https://www.instructables.com/UART-AND-I2C-MODE-SWITCHING-FOR-ATLAS-SCIENTIFIC-E/) to toggle the mode. Blue is I2C mode.
2. Add the following to your device's .yaml config in ESPHome:
```
packages:
 ezo_command: github://TheRealFalseReality/aquapi/common/ezo_commands.yaml@main
```
