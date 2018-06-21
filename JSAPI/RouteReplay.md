本文档描述此 Feature 的 JSON 数据格式，关于其调用方法，可到[此处查看](./feature)。

执行路线重播功能。路线重播指的是利用此前记录的飞机姿态数据，来让飞机自动重复一遍该路线的飞行。

## JSON 格式

```js
{
	"type": "routeReplayFeature",
	"data": {
		"startAction": actionJson,
		"attitudeData": [
			{
				"vx": xxx,
				"vy": xxx,
				"vz": xxx,
				"yaw": xxx
			},
			...
		]
	}
}
```

## 参数说明

### startAction

此字段对应的数据为一个 Action 的 JSON，它将会在飞机**开始执行 RouteReplay**时被调用。

在 RouteReplay 被 Pause/Stop 或者执行完成时，对应的 Action 也会被停止。

### attitudeData

数组内部元素格式与调用 [stopRecordFlightAttitude](./aircraft#stoprecordflightattitude) 接口后返回的数据格式一致。


