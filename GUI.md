# GUI

## Dependencies
[Foxglove studio](https://foxglove.dev/download)

[entr](http://eradman.com/entrproject/)

## To initialize package
```bash
npm i
sudo npm i yarn
```

## Build

### Entr script
```bash
while true; do ls src/* | entr -pd npm run local-install; done
```

###
To build
npm run local-install


## To run the bridge node, it is recommended to use the provided launch file:
roslaunch --screen foxglove_bridge foxglove_bridge.launch port:=8765

## Open a new connection using Foxglove WebSocket using this URL
```
ws://0.0.0.0:8765
```

See: https://github.com/foxglove/ros-foxglove-bridge

