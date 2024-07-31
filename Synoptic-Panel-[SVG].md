## Version information and other notes

**Note the feature is available from version 2.7.1 however it is in alpha version.**

**[Detailed information for the developer](https://github.com/SCADA-LTS/Scada-LTS/blob/develop/scadalts-ui/src/views/SynopticPanel/README.md)**

[Youtube tutorial video - Subscribe to the channel if you need such content](https://www.youtube.com/watch?v=1za1GMlaUJk)

## Field id requirements
Id field in svg file, must match the regex:

`SLTS_((waterlevel|fan|point|state|valve)_\d|(_(background\b|background_right|background_left|value)))+\b`

So it starts with SLTS_, it must be followed by one of the 5 keywords (waterlevel, fan, point, state, valve), and at the end there must be a number, and it may or may not be: _background, _background_left, _background_right or _value, moreover, components with such an end are associated with one device/object.

All available possibilities, of course, you can create many objects of a given type, increasing the number:

1. Water Level: (Prefers type: numeric)
- SLTS_waterlevel_1
- SLTS_waterlevel_1_value
- SLTS_waterlevel_1_percentage
- SLTS_waterlevel_1_absolute
- SLTS_waterlevel_1_background

2. Valve: (Prefers type: binary)
- SLTS_valve_1
- SLTS_valve_1_background_left,
- SLTS_valve_1_background_right,
- SLTS_valve_1_value
- SLTS_valve_1_label

3. Point, universal object: (all data type)
- SLTS_point_1
- SLTS_point_1_value
- SLTS_point_1_label

4. Fan: (Prefers type: numeric (infinitely speed control), multistate (stepped speed control), binary (enable/disable))
- SLTS_fan_1
- SLTS_fan_1_background
- SLTS_fan_1_value

5. State: (Prefers type: multistate)
- SLTS_state_1
- SLTS_state_1_value
- SLTS_state_1_label

## Creating SVG graphics

1. We recommend using Inkscape:
[Inkscape Site](https://inkscape.org/)

2. Text fields must be unflow (red-bad, green-good): 
![219632885-8590ebd3-e1c0-4648-b40e-b725d021b3f3_1212](https://user-images.githubusercontent.com/35842300/221939772-a6490a11-b1b5-4780-9f53-237c140eb3f9.png)

3. You can use Group/Layout to organize your views (Not necessary, but recommended for complex view):
![Screenshot 2023-02-17 at 12 31 50](https://user-images.githubusercontent.com/35842300/219640919-a8fa24e3-a1b3-452d-9b2e-62744d0180de.png)
![Screenshot 2023-02-17 at 12 33 06](https://user-images.githubusercontent.com/35842300/219641336-0db475cb-a3ec-465a-949b-8b875320b41e.png)

4. Example SVG:

![milk](https://user-images.githubusercontent.com/35842300/219638835-cb269bda-c424-4c14-be5d-e90d4e78905d.svg)