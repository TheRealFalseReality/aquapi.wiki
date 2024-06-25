# [EZO-PMP - Peristaltic Dosing Pump](https://files.atlas-scientific.com/EZO_PMP_Datasheet.pdf)
[Store Link](https://www.capitalcityaquatics.com/store/p/aquapi-pump-ezo)  
[Documentation](https://files.atlas-scientific.com/EZO_PMP_Datasheet.pdf)

## Setup & Install
Plug into Red label cable of the AquaPi, this is the I2C connection for various EZO circuits.

## Config
### Default Address  
The default address for the EZO-Pump is `103` but I wanted to support all 6 colors Atlas Scientific supplies so I changed the address based on specific colors.  

**White** - 103  
**Red** - 108  
**Green** - 109  
**Orange** - 110  
**Yellow** - 104  
**Blue** - 106  

## Calibrate
[See Guide](https://github.com/TheRealFalseReality/aquapi/wiki/Calibration#ezo-pmp---peristaltic-dosing-pump)

### Blueprints
[See Blueprints](https://github.com/TheRealFalseReality/aquapi/wiki/Blueprints#ezo-pmp---peristaltic-dosing-pump)

# [AquaPi - SnapCam](https://www.capitalcityaquatics.com/store/p/aquapi-snapcam)
[Store Link](https://www.capitalcityaquatics.com/store/p/aquapi-snapcam)  
[ESPHome Documentation](https://esphome.io/components/esp32_camera)

## Setup & Install
[Follow same setup from AquaPi](https://github.com/TheRealFalseReality/aquapi/wiki/Setup-AquaPi#connect-aquapi-to-wifi)

## Config
### Default Config
[Default yaml](https://github.com/TheRealFalseReality/aquapi/blob/main/common/device_base_camera.yaml)

### Sample Config
By default, the camera is in low resolution (640x480) which allows for a higher framerate, but you can raise the resolution at the cost of frames, essentially a snapshot camera.  
Using the [ESPHome](https://www.home-assistant.io/integrations/esphome/) add-on, try this configuration:
```
esp32_camera:
  resolution: 2560x1920
  jpeg_quality: 10
  # vertical_flip: false
  # horizontal_mirror: false
```
If you want to stream it to an NVR like MotionEye or Frigate:
```
esp32_camera_web_server:
  - port: 8080
    mode: stream
  - port: 8081
    mode: snapshot
```