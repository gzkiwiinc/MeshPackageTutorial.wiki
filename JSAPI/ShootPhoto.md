本文档描述此 Action 的 JSON 数据格式，关于其调用方法，可到[此处查看](./feature)。

Package 通过此 Action 来调用相机进行拍照，并且设置相机具体的拍照行为。

## JSON 格式

```JSON
{
	"type": "shootPhotoAction",
	"data": {
		"start": true, // or false, means start or stop this action
		"mode": 0,
		"params": {
			// ------ Burst ------ 
			// Sets the burst shoot count
			"burstCount": 2,
			
			// ------ AEB ------ 
			// The number of pictures to continuously take at one time, enum raw value.
			"aebCount": 2,
			
			// ------ Interval ------
			// The number of photos to capture. [2, 255], while 255 means keep taking photo continuously
			"intervalCaptureCount": 2,
			// The time interval between when two photos are taken
			"intervalInSeconds": 2,
		}
	}
}
```

## 拍照模式 mode

| mode 取值 | 描述 |
| :-: | :-- |
| 0 | Single: 拍摄单张照片 |
| 2 | Burst: 连拍 |
| 3 | AEB: 自动曝光包围 |
| 4 | Interval: 间隔拍照 |

各个模式下所需要的参数见上面 JSON 格式。

