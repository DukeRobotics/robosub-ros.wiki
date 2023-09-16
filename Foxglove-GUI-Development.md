Quick start guide to developing custom extensions for Duke Robotics.

## Dependencies
- [entr](http://eradman.com/entrproject/) for automatic builds
- [Node.js (LTS)](https://nodejs.org/en)
- [Yarn](https://yarnpkg.com/getting-started/install)

## Setup
Each custom extension is housed in a separate package in the `foxglove` directory.
> **NOTE**: Extensions must end with the `-extension` suffix to be tracked for automatic building.

To initialize a package and install all needed dependencies, run:
```bash
cd PACKAGE_NAME
npm ci
```

## Build
### Automatic build
To enable automatic building upon source changes, run
```
./build.sh
```
Continue to run this script during development. To test, reload Foxglove (⌘R/Ctrl+R). Quit using `Ctrl+Z`.

## Manual build
If you need to manually build, run
```bash
npm run local-install
```

## Other documentation
React
- [Create Foxglove Extension](https://github.com/foxglove/create-foxglove-extension)

Foxglove docs
- [Foxglove extensions API](https://foxglove.dev/docs/studio/extensions/getting-started)
- [Foxglove panels](https://foxglove.dev/docs/studio/panels/introduction)

ROS Foxglove Bridge
- [ROS Foxglove Bridge](https://github.com/foxglove/ros-foxglove-bridge])
