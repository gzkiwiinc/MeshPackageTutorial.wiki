# 数据存储

```js
mesh.storage
```

Mesh 的 Swift 环境为 JS 提供了简单的数据存储 API, JS 可以使用这些 API 来进行简单的 key-value 模式的数据存储。

`storage` 对象提供的方法有三个：

```js
// Set item
mesh.storage.setItem(value, key)

// Get item
let item = mesh.storage.getItem(key)
console.log(item)

// Remove item for one key
mesh.storage.removeItem(key)
```

