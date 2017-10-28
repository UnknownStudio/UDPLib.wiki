UDPL提供了简单易用的注解指令API，它位于`team.unstudio.udpl.command`包下，本篇教程我们将讲解如何使用本API。
## 一个简单的指令
注解指令API不需要实现任何接口，只需要使用`@Command`注解标记一个指令处理方法，使指令处理更加简单易懂。
一个简单的指令处理类：
```java
public class ExampleCommand {
	@Command(value = "sendmessage", // 指令名
			senders = Player.class, // 接收的指令发送者类型
			permission = "example.sendmessage") // 执行指令必须的权限
	public void sendMessage(Player player) {
		player.sendMessage("Hello UDPL!");
	}
}
```
接下来在插件的主类注册该指令：
```java
public class ExamplePlugin extends JavaPlugin{

	@Override
	public void onEnable() {
		AnnoCommandManager.builder().name("example").plugin(this).build().addCommand(new ExampleCommand()).registerCommand();
	}
}
```
最后在plugin.yml文件添加该指令：
```yaml
name: Example
version: 1.0.0
main: ExamplePlugin
commands:
  example:
```
编译插件，在游戏中拥有`example.sendmessage`权限的玩家输入`/example sendmessage`指令即可收到`Hello UDPL!`消息。
