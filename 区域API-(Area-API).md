# 区域API方便于插件创建自己的类似于领地的空间。

## 创建一个Area：

`Area area = new Area(location1,location2);`

创建后需要添加到管理类中

`AreaManager.add(area);`

管理类会在每次关服之前和开服之后自动保存或加载好你设置好的Area，每次开服后无需重新添加。

## 事件

AreaCreateEvent
当创建一个新的Area时

AreaRemoveEvent
当移除一个Area时

PlayerEnterAreaEvent
当玩家进入一个Area时

PlayerLeaveAreaEvent
当玩家走出一个Area时

## 利用多态做一个自己的Area

现在我们希望玩家进入Area时发送一个Title给玩家，如果单单监听玩家进入Area的事件，我们只知道他进入了，但是我们什么也做不了
所以现在我们写一个类

    public class TitleArea extends Area {
        private String message ="";

        public TitleArea(Map<String, Object> map) {
        	super((Location)map.get("point1"),(Location)map.get("point2"));
        	message=(String)map.get("message");
        }

        public TitleArea(Location point1, Location point2) {
        	super(point1, point2);
        }
        
        public void setTitleMessage(String message) {
        	this.message = message;
        }
        
        public String getTitleMessage() {
        	return message;
        }
        
        @Override
        public Map<String,Object> serialize(){
        	Map<String,Object> data = super.serialize();
        	data.put("message", message);
        	return data;
        }
    }

从代码中可以看到，我们需要复写父类的序列化方法，才能保存我们自己的信息，在构造方法中也要添加一个方法

`public TitleArea(Map<String, Object> map)`

这样在服务器加载时，就可以及时反序列化你的类了。

写完我们自己的Area现在监听玩家进入Area并向玩家发送一个Title吧

    public class PlayerEnterAreaListener implements Listener{
        @EventHandler
        public void onListener(PlayerEnterAreaEvent event) {
        	Area area = event.getArea();
        	if(!(area instanceof TitleArea))return;
        	TitleArea titleArea = (TitleArea)area;
        	String message = titleArea.getTitleMessage();
        	sendTitleMessage(event.getPlayer(),message);
        }
    }

在监听到玩家进入Area时，检查这个Area是不是自己的，如果是，强转并使用getTitleMessage()获得我们Title，直接发送，这样我们的任务就完成了。


