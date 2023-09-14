# GUI

## Dependencies
Foxglove

http://eradman.com/entrproject/

```bash
while true; do ls src/* | entr -pd npm run local-install; done
```

npm i

sudo npm i yarn


To build
npm run local-install

If doesn't work
npm install yarn
for every package

## To run the bridge node, it is recommended to use the provided launch file:
roslaunch --screen foxglove_bridge foxglove_bridge.launch port:=8765

## Open a new connection using Foxglove WebSocket using this URL
```
ws://0.0.0.0:8765
```

See: https://github.com/foxglove/ros-foxglove-bridge

