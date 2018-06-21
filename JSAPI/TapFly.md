本文档描述此 Feature 的 JSON 数据格式，关于其调用方法，可到[此处查看](./feature)。

TapFly 即为指点飞行，用户通过在图传上的点击操作来指定飞机的飞行方向。

## JSON 格式

```json
{
  "type": "tapFlyFeature",
  "data": {
  		"x": 0.0,
  		"y": 0.0
  }
}
```

## 参数说明

与 ActiveTrackFeature 类似，(x, y) 表示图传控件上的某个点。(0, 0) 表示图传的左上角，而 (1, 1) 表示图传的右下角。

