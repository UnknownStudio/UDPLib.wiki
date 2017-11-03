UDPL提供了非常简单易用的NMS API，本篇教程讲解如何使用NMS API。

## NmsHelper
NMS API的绝大多数操作都在`NmsHelper`类进行，它目前有两个方法：
```java
public static NmsNBT getNBT(); // 获取NMS NBT处理器
public static NmsItemStack createNmsItemStack(ItemStack itemStack); // 创建一个NMS ItemStack包装
```

## NmsNBT
`NmsNBT`提供`team.unstudio.udpl.nms.nbt`与`net.minecraft.server`的NBT对象之间的相互转换。

## NmsItemStack
`NmsItemStack`提供对`ItemStack`的NBT数据直接操作的方法。