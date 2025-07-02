```
// 创建一个新的 Cesium 视图
const viewer = new Cesium.Viewer('cesiumContainer');

// 定义一个自定义事件
const myCustomEvent = new Cesium.Event();

// 添加一个监听器到自定义事件上
const subscription = myCustomEvent.addEventListener(function(message) {
    console.log('收到消息:', message);
});

// 模拟一些操作后触发事件
setTimeout(() => {
    myCustomEvent.raiseEvent('Hello, Cesium!');
}, 3000);

// 移除监听器（可选）
setTimeout(() => {
    subscription();
    console.log('监听器已移除');
}, 6000);
```