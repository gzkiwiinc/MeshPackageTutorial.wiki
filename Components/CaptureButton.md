# CaptureButton

![image](https://github.com/gzkiwiinc/MeshPackageTutorial/wiki/components/images/capture_button.png)

用于控制飞机拍照(Capture)或者录像(Record)的按钮：

```xml
<capturebutton type={myStore.captureButtonType} title={myStore.buttonTitle} on-click={xxx}>
</capturebutton>
```

```jsx
import { CaptureButton } from 'mesh-envoy-tag'

const button = (
  <CaptureButton
    onClick={linkEvent(capture, this)}
    capturing={this.state.capturing}
    type="capture"
    title={this.state.capturing ? 'stop' : 'capture'}
  />
)
```

|名称|作用|必须|可否更改|
|---|---|---|---|
|type|控制 button 样式:<br> "capture": 拍照样式<br> "record": 录像样式|true|false|
|title|button 的标题|false|true|
|capturing|Bool: button 状态|false|true|

|事件|触发条件|附带参数|
|---|---|---|
|click|点击按钮|无|

