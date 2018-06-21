# VerticalList

![image](https://github.com/gzkiwiinc/MeshPackageTutorial/wiki/components/images/vertical_list.png)

竖向选择菜单

```xml
<verticallist selected={myStore.selectedIndex} size="stretch" on-change={xxx}>
  <item>{myStore.item0}</item>
  <item>{myStore.item1}</item>
  <item>{myStore.item2}</item>
  <item>{myStore.item3}</item>
</verticallist>
```

```jsx
const { VerticalList } from 'mesh-envoy-tag'

const list = (
  <VerticalList 
    selected={ this.state.selected }
    size="stretch"
    alignment="bottom"
    onChange={ linkEvent(change, this) } >
      <VerticalList.Item>{items.item0}</VerticalList.Item>
      <VerticalList.Item>{items.item1}</VerticalList.Item>
      <VerticalList.Item>{items.item2}</VerticalList.Item>
      <VerticalList.Item>{items.item3}</VerticalList.Item>
  </VerticalList>
)
```

## Item

|名称|作用|必须|可否更改|
|---|---|---|---|
|text|选项的文字内容|true|true|

