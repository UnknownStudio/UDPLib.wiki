UDPL提供了非常简单易用的NMS API，该API位于`team.unstudio.udpl.nms`包下，本篇教程讲解如何使用NMS API。

## NmsHelper
NMS API的绝大多数操作都在`NmsHelper`类进行，它目前有两个方法：
```java
public static NmsNBT getNmsNBT(); // 获取NmsNBT实例
public static NmsItemStack createNmsItemStack(ItemStack itemStack); // 创建一个NmsItemStack实例
```

## NmsNBT
`NmsNBT`提供`team.unstudio.udpl.nms.nbt`与`net.minecraft.server`的NBT对象之间的相互转换。

## 如何使用NBT
来自Wiki的关于[NBT格式](https://minecraft-zh.gamepedia.com/NBT%E6%A0%BC%E5%BC%8F)的解释：
> NBT（二进制命名标签）格式为Minecraft中用于向文件中存储数据的一种存储格式。Notch在此规范中为此格式作了简略的介绍。NBT格式以树形结构并配以许多标签的形式存储数据。所有的标签都有一个独立的ID和名称。最早的已知NBT格式版本是Minecraft Beta1.3中引入的19132；随着铁砧的引入，增加了一个整型数组变量，版本号也随之更新至19133。NBT标签的历史最早可以追溯到Minecraft Indev，当时只有0到10这11个标签可用。

UDPL中NBT对照表如下：

| team.unstudio.udpl.nms.nbt | net.minecraft.server | 对应Java类型 |
| :------------------------: | :------------------: | :---------: |
| NBTTagCompound | NBTTagCompound | Map\<String,NBTBase\> |
| NBTTagList | NBTTagList | List\<NBTBase\> |
| NBTTagByte | NBTTagByte | byte |
| NBTTagShort | NBTTagShort | short |
| NBTTagInt | NBTTagInt | int |
| NBTTagLong | NBTTagLong | long |
| NBTTagFloat | NBTTagFloat | float |
| NBTTagDouble | NBTTagDouble | double |
| NBTTagString | NBTTagString | String |
| NBTTagByteArray | NBTTagByteArray | byte[] |
| NBTTagIntArray | NBTTagIntArray | int[] |
| NBTTagLongArray | NBTTagLongArray | long[] |
| NBTTagEnd | NBTTagEnd |  |

## NmsItemStack
`NmsItemStack`提供对`org.bukkit.inventory.ItemStack`的NMS直接操作的方法。例如，创建一个NmsItemStack对象：
```java
NmsItemStack nmsItemStack = NmsHelper.createNmsItemStack(itemStack);
```
通过NBT对物品的名字进行操作：
```java
ItemStack itemStack = player.getInventory().getItemInMainHand();
NmsItemStack nmsItemStack = NmsHelper.createNmsItemStack(itemStack);
NBTTagCompound tag = nmsItemStack.hasTag() ? nmsItemStack.getTag() : new NBTTagCompound();
NBTTagCompound display = tag.getCompound("display");
display.setString("Name", "UDPL Item");
tag.set("display", display);
nmsItemStack.setTag(tag);
itemStack = nmsItemStack.getBukkitItemStack();
```
