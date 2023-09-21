Quick start guide to developing custom extensions for Duke Robotics.

## Dependencies
- [entr](http://eradman.com/entrproject/) for automatic builds
- [Node.js (LTS)](https://nodejs.org/en)
- [Yarn](https://yarnpkg.com/getting-started/install): Yarn should already be installed once you run `install.sh`.

### For Mac users with Homebrew installed
You can install all of these using Homebrew:
```bash
brew install npm
brew install entr
```

## Setup
Each custom extension is housed in a separate package in the `foxglove` directory.
> **NOTE**: Extensions must end with the `-extension` suffix to be tracked for automatic building. For example, `test-extension`.

To initialize a package and install all needed dependencies, if you haven't done so already, in the `foxglove` directory, run
```bash
./install.sh
```

## Build
### Automatic build (Single Extension)
To enable automatic building upon source changes, open a new terminal, navigate to `robosub-ros/foxglove/{name}-extension`, and run
```bash
while true; do ls src/* | entr -pd npm run local-install; done
```
Leave this running in the background during development. It will detect any changes you make to any of the extension source codes, and automatically "build" the extension package again. To test out your changes in real time, reload Foxglove (⌘+R/Ctrl+R). Quit using `Ctrl+Z`.

### Automatic build (All Extensions)
To enable automatic building upon source changes, open a new terminal, navigate to `robosub-ros/foxglove/`, and run
```bash
./build.sh
```

## Manual build
If you need to manually build, navigate to the appropriate `-extension` folder, and run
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
