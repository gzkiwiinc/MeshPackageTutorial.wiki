本文档描述此 Feature 的 JSON 数据格式，关于其调用方法，可到[此处查看](./feature)。

物体选择跟踪，通过在 VideoPreviewer 中选出跟踪目标进行自动跟踪。

## JSON 格式

```json
{
  "type": "activeTrackFeature",
  "data": {
	  "x": 0.0,
	  "y": 0.0,
	  "width": 0.0,
	  "height": 0.0,
	  "mode": 0,
	  "autoConfirm": false
  }
}
```

## 参数说明

### mode

|Type|Description|
|---|---|
|0|Trace：固定距离跟踪|
|1|Profile, 水平跟踪|

