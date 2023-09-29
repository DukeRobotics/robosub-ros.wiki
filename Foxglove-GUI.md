Duke Robotics uses [Foxglove](https://foxglove.dev/studio) as its data visualization and controls platform.

## Dependencies
- [Node.js (LTS)](https://nodejs.org/en)
- [Foxglove Studio](https://foxglove.dev/download)

## Install
1. Navigate to the `foxglove` directory, then run
```
./install.sh
```
to install our custom extensions in your `~/.foxglove-studio/extensions/` directory.

2. Launch Foxglove (or restart if already running).

Our custom panels will appear in Foxglove with an ending suffix `[local]`.

## Onboard connection over Foxglove
1. On `onboard`, launch the Foxglove WebSocket bridge node:
```bash
roslaunch --screen foxglove_bridge foxglove_bridge.launch port:=8765
```

2. In Foxglove, open a `Foxglove WebSocket` connection using the appropriate URL:
```
ws://localhost:8765     # Local container
ws://192.168.1.1:8765   # Robot
```

## Layouts
Controls Monitor: 6 graphs for each control axis (x, y, z, roll, pitch, yaw) plotting setpoint and control effort against time. Used to test responsiveness of robot during PID tuning.

Controls GUI: Control efforts/PID performance, PID constants editing, Thruster speeds, Record bag files

Piloting GUI: Enable/disable controls, keyboard, joystick, robot orientation, desired power, image views for cameras, fire torpedoes

CV-Sonar-Acoustics GUI: Image views with detections, sonar images, raw cv/sonar objects (mini-slam in future), record bag files, acoustics

System Usage GUI: CPU, RAM, Humidity, Battery voltage
