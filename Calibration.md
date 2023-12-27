Calibration Instructions

TO-DO
Add method to change to I2C mode 

text:
  - platform: template
    name: pH - CUSTOM Command
    id: command_ph
    mode: text
    entity_category: "Config"
    disabled_by_default: true
    optimistic: true
    on_value:
        then:
          - logger.log:
              format: "%s"
              args: ["x.c_str()"]

  # Send Custom EZO Command - pH
  - platform: template
    name: "pH - Send CUSTOM EZO Command"
    id: send_command_ph
    entity_category: "Config"
    disabled_by_default: true
    on_press:
      then:
        - lambda: |-
            id(ph_ezo).send_custom(id(command_ph).state);