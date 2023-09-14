# Foxglove GUI
Duke Robotics uses [Foxglove](https://foxglove.dev/studio) as its data visualization and controls platform.

## Install
1. Ensure you have [Foxglove Studio](https://foxglove.dev/download) installed.

2. Run
```
foxglove/install.sh
```
to install our custom extensions in your `~/.foxglove-studio/extensions/` directory.

3. Launch Foxglove (or restart if already running).

Our custom panels will appear with an ending suffix `[local]`.

## Onboard connection over Foxglove
1. In *onboard*, Launch the Foxglove WebSocket bridge node:
```bash
roslaunch --screen foxglove_bridge foxglove_bridge.launch port:=8765
```

2. In Foxglove, open a `Foxglove WebSocket` connection using the following URL:
```
ws://0.0.0.0:8765       # Local container
ws://192.168.1.1:8765   # Robot
```

## Development
### Dependencies
- Automatic building: [entr](http://eradman.com/entrproject/)
- [Node.js (LTS)](https://nodejs.org/en)

### Setup
Each custom extension is housed in a separate package in the `foxglove` directory. Use the following steps for each package:

To initialize a package and install all needed dependencies, run:
```bash
cd PACKAGE_NAME
npm i
npm i yarn
```

### Build

#### Automatic building
To enable building upon source changes, run
```
./build.sh
```
Continue to run this script during development. To test, reload Foxglove using "⌘R/CTRL+R".

#### Manual build
npm run local-install

## Other documentation
React
- [Create Foxglove Extension](https://github.com/foxglove/create-foxglove-extension)

Foxglove docs
- [Foxglove extensions API](https://foxglove.dev/docs/studio/extensions/getting-started)
- [Foxglove panels](https://foxglove.dev/docs/studio/panels/introduction)

ROS Foxglove Bridge
- [ROS Foxglove Bridge](https://github.com/foxglove/ros-foxglove-bridge])

