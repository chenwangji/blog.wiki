## Vue 源码

vue 常用于获取类似 `str = "a.b"` 的一个逻辑
```javascript
let arr = str.split('.')
let val = vm

arr.forEach(arr => {
  val = val[arr] // 最后获取到 this.a.b 的值
})
```