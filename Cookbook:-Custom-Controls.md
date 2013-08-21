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

A few more details:
"[...]
feedback_command: Like command, but you can defined a regular expression that will be checked against messages sent by the printer and allow displaying the extracted groups in the UI, e.g. "M114" ->
"ok C: X:10.00 Y:3.20 Z:5.20 E:1.24" -> "Current position is (10.00, 3.20, 5.20), E = 1.24". Uses Python's "str.format" method to merge the matched sub groups from the given regex ("(...)") into the template format string.
[...]"

## Calibration controls for delta printers.

These controls allow you to quickly move between the three points used during delta calibration. Simply move to the desired point, jog the nozzle down (either with an LCD controller or octoprint), adjust your end stops, rinse and repeat. 

```
- children:
  - commands:
    - G28
    - G0 Z%(height)s F1500
    input:
    - default: 5
      name: Height
      parameter: height
    name: Move Z
    type: parametric_commands
  - commands:
    - G28
    - G0 X0 Y90 Z%(height)s F1500
    input:
    - default: 5
      name: G0 X0 Y90 Z
      parameter: height
    name: Zero Z axis
    type: parametric_commands
  - commands:
    - G28
    - G0 X77.94 Y-45 Z%(height)s F1500
    input:
    - default: 5
      name: G0 X77.94 Y-45 Z
      parameter: height
    name: Zero Y Axis
    type: parametric_commands
  - commands:
    - G28
    - G0 X-77.94 Y-45 Z%(height)s F1500
    input:
    - default: 5
      name: G0 X-77.94 Y-45 Z
      parameter: height
    name: Zero X Axis
    type: parametric_commands
  name: Calibrate
  type: section
```
If you want to use these to also jog up and down to a specific location you can remove the G28 command. 

Source: [Configuration-Page](https://github.com/foosel/OctoPrint/wiki/Configuration) of this Wiki