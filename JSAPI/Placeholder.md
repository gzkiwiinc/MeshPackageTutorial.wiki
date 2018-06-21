本文档描述此 Feature 的 JSON 数据格式，关于其调用方法，可到[此处查看](./feature)。

Placeholder 顾名思义就是一个用于「占位」的 Feature，它的存在是为了解决「拍照」以及「录像」等等这类**只执行 Action**的 Feature 需求。
> 例如 Personal Package 中的 Shoot Photo Feature，它仅执行拍照，没有其他飞行相关的操作，此时 Package 便可以利用 Placeholder Feature 来实现此 Feature 的需求。

## JSON 格式

```json
{
  "type": "placeholderFeature",
  "data": {
    "beginAction": actionJson
  }
}
```

## beginAction

指定这个 Feature 开始执行时，需要触发的 Action.


