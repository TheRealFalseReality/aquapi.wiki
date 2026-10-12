# AquaPi Sensors & EZO Circuits Calibration Instructions

This guide provides step-by-step instructions to calibrate various AquaPi EZO circuits. Refer to official **[Atlas Scientific Documentation](https://atlas-scientific.com/)** for detailed probe specifications and additional commands.

### Use Official [Atlas Scientific Calibration Solutions](https://atlas-scientific.com/calibration-solutions/) for best results - Link to their store

> [!Important]
>- ALWAYS wait for readings to stabilize for any calibration before sending the `calibrate` command. Recommended at least 2 minutes each.


> [!NOTE]
>- ***If you can't see any entities mentioned, they may be "Disabled by Default". Click on "+X disabled entities" in the device's entity list to bring up that entities' menu, and toggle "Enable".***
>- These instructions assume you are using the Home Assistant UI or the ESPHome Web Server.
>- Use entities under **AquaPi Device Integrations** in Home Assistant for easier calibration. Calibration commands can be sent using selector entities or the "Actions" feature under **Developer Tools**.
>- Proper probe handling is critical: Always rinse each probe with RO or distilled water after use, shake gently to remove air bubbles, and allow readings to stabilize for at least 30 seconds prior to calibration.
>- Check that the white connector is securely attached to EZO circuits, as loose connections can prevent detection.
>- Consider adding **custom cards** (see example at the end) for easy access to relevant calibration entities in Home Assistant.

> [!TIP]
>- Alternatively, you can visit the Datasheet for all of the EZO circuits, and use the relevant `action` in Home Assistant, `AQUAPI_PARAMETER_custom_command` to send a custom command, based on the commands given in the datasheet. For example, `aquapi_XXXXXX_ph_custom_command` with value `command: Find` will blink the LED and some will return results that can be viewed in the AquaPi's log.

---

## [EZO-EC - Conductivity](https://github.com/TheRealFalseReality/aquapi/wiki/Additional-Information,-Sensors-&-Commands-and-Add%E2%80%90ons#ezo-ec---conductivity)
- [Store Link](https://www.capitalcityaquatics.com/store/p/aquapi-ec-ezo)  
- [Datasheet](https://files.atlas-scientific.com/EC_EZO_Datasheet.pdf)  
> [!NOTE]
>- **Never do a blind calibration!** Issuing a calibration command before the readings stabilize will result in drifting readings.


### Calibration Steps
1. **Set Output Units**:  
   Use the entity `EC - Command Select` to select `Output Units - All (Default)` and press the "Send Command" button.
2. **Dry Calibration @ 0 µS/cm**:  
   - Take continuous readings until they stabilize.
   - Select and send the `Calibrate @ DRY` command. This will reset all previous calibrations.
3. **Low Calibration @ 12,880 µS/cm**:  
   - Take continuous readings until they stabilize.
   - Select and send the `Calibrate @ LOW = 12880` command. Note: Readings do not change after this step.
4. **High Calibration @ 80,000 µS/cm**:  
   Select and send the `Calibrate @ HIGH = 80000` command. Readings will update after this step.
5. **Verify Calibration**:   
   Select `Check Calibration`. Confirm that `sensor.aquapi_XXXXXX_ec_command_result` outputs `2` if both points are calibrated.
6. **TDS Value Adjustment (Recommended for Saltwater environments)**:  
   Select and send `Set TDS Value to NaCl - 0.48` for more accurate results when measuring Total Dissolved Solids.

<img width="741" height="962" alt="Screenshot 2026-06-19 192106" src="https://github.com/user-attachments/assets/429bc6c5-69bf-49cf-bb8c-d99991ae2547" />
<img width="1504" height="959" alt="Screenshot 2026-06-19 192113" src="https://github.com/user-attachments/assets/53ebf246-c9a7-4620-a156-00889a4f329f" />


---

## [EZO-PH - pH](https://github.com/TheRealFalseReality/aquapi/wiki/Additional-Information,-Sensors-&-Commands-and-Add%E2%80%90ons#ezo-ph---ph)
- [Store Link](https://www.capitalcityaquatics.com/store/p/aquapi-ph-ezo-circuit-probe)  
- [Datasheet](https://files.atlas-scientific.com/pH_EZO_Datasheet.pdf)  

> [!NOTE]
>- **Avoid extended stabilization time.** Letting the probes pre-calibrtion readings stabilize over an extended period will cause your calibrated readings to take a long time to stabilize. Avoid frequent recalibrations.

### Calibration Steps

1. **Midpoint Calibration (7.0 pH solution)**:
   - Take continuous readings until they stabilize.
   - Use `pH - Command Select`.
   - Select and send the `Calibrate @ MID = 7` command.
2. **Low Calibration (4.0 pH solution)**:
   - Take continuous readings until they stabilize.
   - Select and send the `Calibrate @ LOW = 4` command.
3. **High Calibration (10.0 pH solution)**:
   - Take continuous readings until they stabilize.
   - Select and send the `Calibrate @ HIGH = 10` command.
   - Alternatively, you may use a `10.01` solution and corresponding command if available.
4. **Verify Calibration**:
   - Select and send the `Check Calibration` command.
   - Verify that `sensor.aquapi_XXXXXX_ph_command_result` outputs:
     - `2` for a two-point calibration (Low + Mid).
     - `3` for a three-point calibration (Low, Mid, High).

<img width="750" height="938" alt="Screenshot 2026-06-19 191101" src="https://github.com/user-attachments/assets/2c54e830-6033-4520-b50a-78c89ad9a79c" />


---

## [EZO-DO - Dissolved Oxygen](https://github.com/TheRealFalseReality/aquapi/wiki/Additional-Information,-Sensors-&-Commands-and-Add%E2%80%90ons#ezo-do---dissolved-oxygen)
- [Store Link](https://www.capitalcityaquatics.com/store/p/aquapi-do-ezo)  
- [Datasheet](https://files.atlas-scientific.com/DO_EZO_Datasheet.pdf)  

> [!NOTE]
>- The dissolved oxygen probe reacts with oxygen in the water, the more oxygen it reacts with the more the probe is depleted of its electrolyte solution. Typically a dissolved oxygen probe will last ~2 years before the electrolyte is depleted (results will vary). When the electrolyte is depleted, the probe will read very low numbers. Best practice is to replace the electrolyte solution and HDPE membrane every 1 – 2 years.
> [!TIP]
>- **Confirm the D.O. probe is working correctly.** Take readings in air first: over 10 mg/L

### Calibration Steps
1. **Set Output Units**:  
   Use the `DO - Command Select` entity to select `Output Units - All (Default)` and press the "Send Command" button.
2. **Low Calibration (0 mg/L or 0% O₂)**:
   - Submerge the sensor probe in 0 mg/L solution.
   - Take continuous readings until they reach zero. If the readings to not reach zero after four hours, calibrate to zero anyway. 
   - Select and send `Calibrate @ 0%` command for the circuit to recognize the zero-point calibration.
3. **Air Calibration (9.09 mg/L)**:
   - Take continuous readings until they stabilize.
   - Select and send the `Calibrate @ DRY` command (in the open air, at sea level). This will reset all previous calibrations.
4. **Verify Calibration**:
   - Select and send the `Check Calibration` command.
   - Confirm that `sensor.aquapi_XXXXXX_do_command_result` outputs `2` after both calibration steps.
5. **Saltwater Compensation (Recommended)**:
   - Select and send the `Salinity Compensation @ 35ppt` command for saltwater tanks.
   - Verify this setting using the `Salinity Compensation Value` command; the output will include the salinity in `ppt`.

<img width="759" height="927" alt="Screenshot 2026-06-19 191235" src="https://github.com/user-attachments/assets/4a4cca5e-e27d-412c-b3a4-e344916618ba" />

### Recondition the Probe

## Mini
<img width="984" height="758" alt="Screenshot 2026-10-12 173454" src="https://github.com/user-attachments/assets/17af887a-a899-43bd-b420-bd7094703e81" />

## Lab Grade
<img width="741" height="939" alt="Screenshot 2026-10-12 173644" src="https://github.com/user-attachments/assets/cefb0151-a084-4b3c-97d2-b5fc368ea937" />


---

## [EZO-ORP - Oxidation Reduction Potential](https://github.com/TheRealFalseReality/aquapi/wiki/Additional-Information,-Sensors-&-Commands-and-Add%E2%80%90ons#ezo-orp---oxidation-reduction-potential)
- [Store Link](https://www.capitalcityaquatics.com/store/p/aquapi-orp-ezo)  
- [Datasheet](https://files.atlas-scientific.com/ORP_EZO_Datasheet.pdf)  

> [!NOTE]
>- Calibration should be done at least once per year 

### Calibration Steps
1. **Single-Point Calibration (225 mV Solution)**:
   - Take continuous readings until they stabilize.
   - Use the `ORP - Command Select` entity.
   - Select and send the `Calibrate @ 225 mV` command. This will reset previous calibrations.
2. **Verify Calibration**:
   - Select and send the `Check Calibration` command.
   - Confirm that `sensor.aquapi_XXXXXX_orp_command_result` outputs `1`.

<img width="748" height="754" alt="Screenshot 2026-06-19 191759" src="https://github.com/user-attachments/assets/43f1e792-0585-4b1c-86c2-12660d8d8c38" />


---

## [EZO-PMP - Peristaltic Dosing Pump](https://github.com/TheRealFalseReality/aquapi/wiki/Additional-Information,-Sensors-&-Commands-and-Add%E2%80%90ons#ezo-pmp---peristaltic-dosing-pump)
- [Store Link](https://www.capitalcityaquatics.com/store/p/aquapi-pump-ezo)  
- [Documentation](https://files.atlas-scientific.com/EZO_PMP_Datasheet.pdf) 

> [!TIP]
> Set up the dosing pump with tubing and a graduated cylinder. Prime the pump with the `Dose Continuously` button before starting calibration.

### Calibration Steps
1. **Set Initial Volume**:  
   - Enter a specific value (e.g., `10`) into the `Volume to Dose` input field.
   - Use the `Dose Volume` button to dispense the liquid into the graduated cylinder.
2. **Measure Dispensed Volume**:
   - Measure the actual dispensed volume (e.g., it might be 8.4 mL).
   - Input the measured value (e.g., `8.4`) into the `Volume to Dose` field.
   - Press the `Set Calibration Volume` button to save this calibration.
3. **Test Calibration**:
   - Enter a value into `Volume to Dose` (e.g., `10`) and test the pump using the `Dose Volume` button.
   - If the dispensed amount is inaccurate, repeat the steps above to refine calibration.

---

## Sensors Disabled by Default
The following EZO circuits are **disabled by default** in Home Assistant. Ensure you enable them in the Home Assistant UI before using them:
- **EZO-CO₂ Circuit** (Carbon Dioxide)
- **EZO-HUM Circuit** (Humidity)
- **EZO-O₂ Circuit** (Dissolved Oxygen)
- **EZO-RTD Circuit** (Temperature)

To enable them:
1. Navigate to **Settings** > **Devices & Services** > **Entities** in Home Assistant.
2. Filter by `disabled_by_default`.
3. Enable the required entity.

---

## Example Home Assistant Calibration Cards

Provide easy access to calibration commands and sensor values directly in Home Assistant.

### Generic Sensor Calibration Card:
```yaml
type: entities
entities:
  - entity: sensor.aquapi_XXXXXX_conductivity
    name: Conductivity Value
  - entity: sensor.aquapi_XXXXXX_ec_raw_value
    name: Raw Sensor Value
  - entity: sensor.aquapi_XXXXXX_ec_command_result
    name: Command Output
  - entity: select.aquapi_XXXXXX_ec_command_select
    name: Calibration Command Selector
  - entity: button.aquapi_XXXXXX_ec_command_send_selected
    name: Send Command
  - entity: button.aquapi_XXXXXX_ec_read
    name: Start Continuous Reading
header:
  type: graph
  entity: sensor.aquapi_XXXXXX_salinity
title: AquaPi - EC Sensor Calibration
```

---

## [Dallas Temperature](https://github.com/TheRealFalseReality/aquapi/wiki/Additional-Information,-Sensors-&-Commands-and-Add%E2%80%90ons#temperature-sensor---dallas)
Calibrating the temperature sensor is optional but can improve accuracy.

### Calibration Materials
- **Ice water** (use a cup with plenty of ice).
- **Boiling water** (exercise caution to prevent burns).

### Calibration Steps
1. **Boiling Water Calibration**:
   - Place the temperature probe in boiling water.
   - Wait 1–2 minutes for stabilization.
   - **Record the temperature**, which should read close to 100°C (adjust for altitude if necessary).
2. **Freezing Water Calibration**:
   - Submerge the probe in ice water (ensure good ice coverage).
   - Position the probe in the middle of the cup, not touching the sides or bottom.
   - Wait 1–2 minutes for stabilization.
   - **Record the temperature**, which should read close to 0°C.
3. **Configure ESPHome Offsets**:
   - Edit your ESPHome configuration file to adjust the recorded offsets:
     ```yaml
     substitutions:
       cal_0: "Recorded Freezing Temp (e.g., 2.0)"
       cal_100: "Recorded Boiling Temp (e.g., 97.0)"
     ```
   - Restart the AquaPi and compare readings with an analog thermometer.

### Probe Cleaning
<img width="746" height="415" alt="Screenshot 2026-10-12 173830" src="https://github.com/user-attachments/assets/8b844d8d-f83f-42c2-956d-5efa4dcc32b7" />


**Need More Help?**  
- Check the [AquaPi Wiki](https://github.com/TheRealFalseReality/aquapi/wiki) or consult the official [Atlas Scientific Documentation](https://www.atlas-scientific.com/embedded-solutions/embedded-circuits/) for advanced calibration and configuration options.