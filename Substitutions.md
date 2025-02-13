# Customize Your Device
You can alter these substitutions when using ESPHome to configure your firmware to change any default ports or intervals.

```
substitutions:
  name: aquapi
  friendly_name: AquaPi

  # Logger Level
  # Can use VERBOSE for more information
  logger: "DEBUG" 

  # pins
  dallasPin: "16"
  opticalHighPin: "33" # blue
  opticalLowPin: "32" # yellow
  auxPin1: "26"
  auxPin2: "27"
  sdaPin: "21" # blue
  sclPin: "22" # yellow
  
  # EZO Circuit Addresses
  # pH circuit, who's address is 99
  addPH: "99"
  # EC circuit, who's address is 100
  addEC: "100"
  # ORP circuit, who's address is 98
  addORP: "98"
  # DO circuit, who's address is 97
  addDO: "97"
  # RTD circuit, who's address is 102
  addRTD: "102"
  # PMP White, who's default address is 103
  addPMP_white: "103"
  # PMP Red - Waste Water
  addPMP_red: "108"
  # PMP Green - Clean Water
  addPMP_green: "109"
  # PMP Orange
  addPMP_orange: "110"
  # PMP Blue
  addPMP_blue: "106"
  # PMP Yellow
  addPMP_yellow: "104"
  # HUM circuit, who's address is 111
  addHUM: "111"
  # CO2 circuit, who's address is 105
  addCO2: "105"

  # Calibration variables
  # 0C using Ice Water; 100C using Boiling Water  
  # Calibration Temp. 1
  cal_0: "0.0"
  cal_100: "100.0"
  # Calibration Temp. 2
  cal_0_2: "0.0"
  cal_100_2: "100.0"

  # Sensor update intevals. 60s = 1 minute, never = disable updates
  # Water Level
  update_water: "1s"
  # Temp. Probes
  update_temp: "60s"
  # EZO pH
  update_ph: "60s"
  # EZO EC
  update_ec: "60s"
  update_button_ec: "60s"
  # EZO DO
  update_do: "60s"
  update_button_do: "60s"
  # EZO RTD
  update_rtd: "60s"
  # EZO PMP
  update_pmp_white: "60s"
  update_pmp_green: "60s"
  update_pmp_red: "60s"
  update_pmp_orange: "60s"
  update_pmp_yellow: "60s"
  update_pmp_blue: "60s"
  # EZO HUM
  update_hum: "60s"
  update_button_co2: "60s"
  # EZO CO2
  update_co2: "60s"
  update_button_hum: "60s"
  # EZO ORP
  update_orp: "60s"

```

## Basic Mode
Just got the AquaPi without any add-ons and tired of seeing errors in the logs?
```
substitutions:
  update_ph: "never"
  update_ec: "never"
  update_button_ec: "365days"
  update_do: "never"
  update_button_do: "365days"
  update_rtd: "never"
  update_hum: "never"
  update_button_hum: "365days"
  update_co2: "never"
  update_button_co2: "365days"
  update_orp: "never"
  update_pmp_white: "never"
  update_pmp_green: "never"
  update_pmp_red: "never"
  update_pmp_orange: "never"
  update_pmp_yellow: "never"
  update_pmp_blue: "never"
```