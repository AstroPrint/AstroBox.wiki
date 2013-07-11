# Cookbook: Custom Controls

This node's purpose is to collect useful custom controls you can add to OctoPrint's [configuration](https://github.com/foosel/OctoPrint/wiki/Configuration) in the `controls` section to fulfill certain tasks. Feel free to contribute!

## Fan control

Adds two controls, one parametric control for enabling the fan which also allows you to specify the speed as a value between 0 (off) and 255 (full speed), and one simple button for turning the fan off.

    - name: Enable Fan
      type: parametric_command
      command: M106 S%(speed)s
      input:
        - name: Speed (0-255)
          parameter: speed
          default: 255
    - name: Disable Fan
      type: command
      command: M107

## Get current position

**[devel only]** Adds a command that queries the current position of the print head and extruder from the printer, parses the corresponding response and displays it in the UI.

    - name: Get Position
      type: feedback_command
      command: M114
      regex: "X:([0-9.-]+)Y:([0-9.-]+)Z:([0-9.-]+)E:([0-9.-]+)"
      template: "Position: X={0}, Y={1}, Z={2}, E={3}"