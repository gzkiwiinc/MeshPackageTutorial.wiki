# Aircraft 的信息获取以及设置

```js
mesh.aircraft
```

通过 aircraft 属性，JS 可以访问当前客户端连接的飞机的一些属性，以及调用某些方法对飞机进行设置，或者记录数据。

**注意**

当用户没有连接飞机，或者连接的飞机断开了，通过 `mesh.aircraft` 会获取到 `undefined`，因此需要做 null check.

## deviceID

```js
mesh.aircraft.deviceID
```

获取当前连接的飞机的 deviceID

## camera

```js
mesh.aircraft.camera
```

通过 camera 属性，JS 可以访问飞机上摄像头的一些属性，以及调用某些方法对 camera 进行设置。

## flightMode

```JS
mesh.aircraft.flightMode
```

 获取飞机当前的飞行模式。参考 DJI [文档](https://developer.dji.com/api-reference/ios-api/Components/FlightController/DJIFlightController_DJIFlightControllerCurrectState.html?search=flightmode&i=0&#djiflightcontroller_djiflightcontrollercurrectstate_flightmode_inline)

## location

```js
mesh.aircraft.location
```

location 代表飞机的当前经纬度以及高度：

```js
mesh.aircraft.location.coordinate.lat
mesh.aircraft.location.coordinate.lng
mesh.aircraft.location.altitude
```

需要注意的是，如果飞机当前的 location 信息不可用，那么将返回的经纬度是 `(-180, -180)`，高度为 0；此外，在中国境内， coordinate 将会被转换成 GCJ02 后再返回给 JS；而在中国境外，coordinate 的坐标系则为 WGS84 坐标系。

## homeCoordinate

```js
mesh.aircraft.homeCoordinate
```

homeCoordinate 代表飞机的返航点，当使用自动返航功能，飞机将朝此方向飞行。飞机的返航点通常在飞机开机时自动进行刷新，也就是取开机后第一次获取到的 GPS 位置作为返航点。

## getMaxFlightHeight

```js
mesh.aircraft.getMaxFlightHeight(callback)
```

callback 接受两个参数：

* **height**：飞机的最大飞行高度，为整形变量，可为空;
* **error**：获取最大高度出错时返回，可为空;

## goHomeHeight

```js
mesh.aircraft.goHomeHeight
```

获取飞机的返航高度。

## setGoHomeHeight

```js
mesh.aircraft.setGoHomeHeight(100, callback)
```

设置飞机的返航高度。当处于非禁飞区，飞机的返航高度为 [20, 500] 米。如果飞机当前的高度大于设置的返航高度，那么飞机将沿着当前高度返航。而如果飞机处于禁飞区，根据禁飞区域的不同，返航的最大高度限制也会不同。

## setHomeLocation

```
mesh.aircraft.setHomeLocation(lat, lng, callback)
```

## setTripodModeEnabled

```JS
mesh.aircraft.setTripodModeEnabled(true, callback)
```

控制「三脚架模式」的开启与关闭。详见 DJI [文档](https://developer.dji.com/api-reference/ios-api/Components/FlightController/DJIFlightController.html?search=tripod&i=1&#djiflightcontroller_settripodmodeenabled_inline)

## startRecordFlightAttitude

```js
mesh.aircraft.startRecordFlightAttitude(onErrorCallback)
```

调用此方法，将开始记录飞机的姿态数据。此功能可被用于 RouteReplay 功能中。其中 onErrorCallback 当飞机在录制过程中遇到错误时，将会被调用。

## stopRecordFlightAttitude

```js
mesh.aircraft.stopRecordFlightAttitude((data, error) => {
  // Handle the data
})
```

调用此方法，来停止记录飞机的姿态数据，并将这段时间内记录的姿态数据返回给 JS 做处理。data 为一个数据，具体格式如下：

```json
[
  {
    ti: 0,    // 与上一个记录的姿态数据的事件间隔，单位为 s
    vx: 1.2,  // 飞机在 X 轴方向上的速度，坐标系为 NED(North-East-Down)，m/s
    vy: 0.4,  // 飞机在 Y 轴方向上的速度
    vz: 0,    // 飞机在 Y 轴方向上的速度
    yaw: 10   // 飞机的 Yaw 角度，即机头与正北方的夹角，单位为度
  },
  ...
]
```

[1]: http://dev.kiwiinc.net/kiwi-team/CoDrone-Server/wikis/mission#feature-%E6%B5%81%E7%A8%8B-1
[2]: http://dev.kiwiinc.net/kiwi-team/CoDrone-Server/wikis/mission#upload-camera-clips
[3]: http://dev.kiwiinc.net/kiwi-team/CoDrone-Server/wikis/mission#%E7%9B%B8%E6%9C%BA%E4%BA%8B%E4%BB%B6

