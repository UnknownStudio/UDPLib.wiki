UDPL提供了简单易用的注解指令API，它位于`team.unstudio.udpl.command`包下，本篇教程我们将讲解如何使用本API。

## 一个简单的指令
注解指令API不需要实现任何接口，只需要使用`@Command`注解标记一个指令处理方法，使指令处理更加简单易懂。
指令处理方法必须是一个`CommandSender`类型的参数，返回类型必须为`void`或`boolean`，必须有`@Command`注解。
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
		AnnoCommandManager.builder().name("example").plugin(this).build().addHandler(new ExampleCommand()).registerCommand();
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

## 参数请求
如上示例指令仅仅只能进行简单的指令处理，如果要求玩家输入参数，就需要使用`@Required`注解和`@Optional`注解，分别对应必要参数和可选参数。其中`@Required`注解的参数必须在第一个参数之后，而`@Optional`注解的参数必须在`@Required`注解之后。
代码示例：
```java
	@Command(value = "sendmessage",
		senders = Player.class,
		permission = "example.sendmessage")
	public void sendMessage(Player player, 
				@Required(name = "消息") String message, // 必要参数，name是参数名
				@Optional(value = "false", name = "前缀") boolean prefix) { // 可选参数，value是默认值，name是参数名
		player.sendMessage(prefix?player.getDisplayName()+":"+message:message);
	}
```
参数会自动转换为对应的类型，输入的参数不足或输入错误类型的参数，就会提示准确的错误信息。

支持的自动转换参数的类型有：`int`,`double`,`float`,`byte`,`short`,`long`,`boolean`,`String`,`Player`,`OfflinePlayer`。

## 默认指令指令处理器
当玩家仅输入`/example`指令时，也可以对它进行处理。仅需要将`@Command`注解的`value`设置为一个空的String类型的数组即可，例如：`@Command(value = {})`