# Foxglove GUI
Duke Robotics uses [Foxglove](https://foxglove.dev/studio) as its data visualization and controls platform. We also implement our own custom panels.

## Install
1. Ensure you have [Foxglove Studio](https://foxglove.dev/download) installed.

2. In `foxglove`, run
```
./install.sh
```
to install our custom extensions in the `~/.foxglove-studio/extensions/` directory.

3. Launch Foxglove (or restart if already running).

Our custom panels will appear with an ending suffix `[local]`.

## Development

### Dependencies
Our GUI platform: [Foxglove studio](https://foxglove.dev/download)
Automatic building: [entr](http://eradman.com/entrproject/)

### To initialize package
```bash
npm i
sudo npm i yarn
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

### Run the bridge node on onboard
roslaunch --screen foxglove_bridge foxglove_bridge.launch port:=8765

### Open a new connection using Foxglove WebSocket using this URL
```
ws://0.0.0.0:8765
```

## Other documentation
React
- [Create Foxglove Extension](https://github.com/foxglove/create-foxglove-extension)

Foxglove docs
- [Foxglove extensions API](https://foxglove.dev/docs/studio/extensions/getting-started)
- [Foxglove panels](https://foxglove.dev/docs/studio/panels/introduction)

ROS Foxglove Bridge
- [ROS Foxglove Bridge](https://github.com/foxglove/ros-foxglove-bridge])

