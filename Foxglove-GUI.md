Duke Robotics uses [Foxglove](https://foxglove.dev/studio) as its data visualization and controls platform.

## Install
1. Ensure you have [Foxglove Studio](https://foxglove.dev/download) installed.

2. Run
```
foxglove/install.sh
```
to install our custom extensions in your `~/.foxglove-studio/extensions/` directory.

3. Launch Foxglove (or restart if already running).

Our custom panels will appear in Foxglove with an ending suffix `[local]`.

## Onboard connection over Foxglove
1. On `onboard`, launch the Foxglove WebSocket bridge node:
```bash
roslaunch --screen foxglove_bridge foxglove_bridge.launch port:=8765
```

2. In Foxglove, open a `Foxglove WebSocket` connection using the appropriate URL:
```
ws://0.0.0.0:8765       # Local container
ws://192.168.1.1:8765   # Robot
```

## Layouts
[Controls Monitor](https://studio.foxglove.dev/?layoutId=d38210d8-b676-44e1-86a5-6c7cb84c224f&openIn=desktop)

Controls GUI: Control efforts/PID performance, PID constants editing, Thruster speeds, Record bag files

Piloting GUI: Enable/disable controls, keyboard, joystick, robot orientation, desired power, image views for cameras, fire torpedoes

CV-Sonar-Acoustics GUI: Image views with detections, sonar images, raw cv/sonar objects (mini-slam in future), record bag files, acoustics
