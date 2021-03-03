---
typora-copy-images-to: Pictures
---

##### Material资源检查

材质球在换shader之后，会引用之前shader用过的贴图，需要清理多余的贴图依赖。方法是

序列化材质球，遍历材质球属性面板使用的贴图和shader依赖的贴图，删除多余依赖的贴图。

工具：

![1602754483178](Pictures/1602754483178.png)

