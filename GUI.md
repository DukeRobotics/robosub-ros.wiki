# GUI

## Dependencies
Our GUI platform: [Foxglove studio](https://foxglove.dev/download)
Automatic building: [entr](http://eradman.com/entrproject/)

## To initialize package
```bash
npm i
sudo npm i yarn
```

## Build

### Automatic building
```bash
while true; do ls src/* | entr -pd npm run local-install; done
```

### Manual build
npm run local-install

## Run the bridge node on onboard
roslaunch --screen foxglove_bridge foxglove_bridge.launch port:=8765

## Open a new connection using Foxglove WebSocket using this URL
```
ws://0.0.0.0:8765
```

Other documentation
https://github.com/foxglove/ros-foxglove-bridge

