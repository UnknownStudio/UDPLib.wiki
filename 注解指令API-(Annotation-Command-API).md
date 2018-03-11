UDPL提供了简单易用的注解指令API，并使用高效的ASM实现。它位于`team.unstudio.udpl.command`包下，本篇教程我们将讲解如何使用本API。

## 一个简单的指令
注解指令API不需要实现任何接口，只需要使用`@Command`注解标记一个指令处理方法，使指令处理更加简单易懂。
指令处理方法必须是一个`CommandSender`类型的参数，必须有`@Command`注解，返回类型建议为`void`（其他返回类型不接收）。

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
main: team.unstudio.udpl.example.ExamplePlugin
commands:
  example:
```
编译插件，在游戏中拥有`example.sendmessage`权限的玩家输入`/example sendmessage`指令即可收到`Hello UDPL!`消息。

### 不安全的指令注册
如果你不希望修改plugin.yml文件，可以使用不安全的指令注册来直接注册指令。
```java
AnnoCommandManager.builder().name("example").plugin(this).build().addHandler(new ExampleCommand()).unsafeRegisterCommand();
```

## 参数请求
如上示例指令仅仅只能进行简单的指令处理，如果要求玩家输入参数，就需要使用`@Required`注解和`@Optional`注解，分别对应必要参数和可选参数。其中`@Required`注解的参数必须在第一个参数之后，而`@Optional`注解的参数必须在`@Required`注解之后。

>　在UDPLib 1.2.0版本以后，`@Required`和`@Optional`注解的参数可以不固定顺序，但是输入指令仍遵循`@Required`注解的参数在前，`@Optional`注解的参数在后的原则。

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

## 可变参数接收
如果希望接收玩家输入的多余参数，可在指令处理方法参数的最后增加一个`String[]`类型的参数，例如：
```java
@Command(value = "command", // 指令名
	senders = Player.class) // 接收的指令发送者类型
public void example(Player player, @Required(name = "参数1") String arg1, @Optional(name = "参数2") String arg2, String[] args) { // 可选参数，value是默认值，usage是参数的用法
	// do something
}
```

## 指令别名
如果希望不同名字的指令使用同一个指令处理器，可以使用`@Alias`注解。例如：
```java
@Command(value = {}, // 指令名
	senders = Player.class) // 接收的指令发送者类型
@Alias("help") // 指令别名
@Alias("info") // 指令别名
public void example(Player player) { // 可选参数，value是默认值，usage是参数的用法
	// do something
}
```
这样，玩家输入`/example`或`/example help`或`/example info`时，都会调用同一个指令处理器。

## 自定义参数处理器
如果希望添加对其他参数的自动转换，可以实现`CommandParameterHandler`接口，现在我们希望增加一个`Material`类型的参数处理器，代码如下：
```java
public class MaterialParameterHandler implements CommandParameterHandler{

	@Override
	public Object transform(String value) { // 参数转换
		return Material.valueOf(value);
	}
	
	@Override
	public List<String> tabComplete(String value) { // 自动补全
		return Arrays.stream(Material.values())
			.map(material->material.name())
			.filter(material->material.startsWith(value))
			.collect(Collectors.toList());
	}

	@Override
	public Class<?> getType() { // 补全的参数类型
		return Material.class;
	}
}
```

接下来，在指令注册中添加自定义的参数处理器:
```java
AnnoCommandManager.builder().name("example").plugin(this)
.parameterHandler(new MaterialParameterHandler()) // 添加参数处理器
.build().addHandler(new ExampleCommand()).registerCommand();
```

现在，就可以在指令处理类中使用了，一个给予玩家物品的指令例子如下：
```java
@Command(value = "give",
	senders = Player.class,
	permission = "example.give")
public void give(Player player, 
		@Required(name = "物品") Material material,
		@Optional(value = "1", name = "数量") int amount,
		@Optional(value = "0", name = "损害值") short damage) {
	player.getInventory().addItem(new ItemStack(material, amount, damage));
}
```

## 自动补全处理器
如果希望为指令添加一个可变的自动补全处理器，可以使用`@TabComplete`注解。自动补全处理方法参数必须只有`String[]`类型的一个参数，且返回值必须是`List<String>`类型。

> 在UDPLib 1.2.0版本以后，自动补全处理器可以选择接收CommandSender，并且支持指定CommandSender类型和所需权限。

示例如下：
```java
private static final String[] COMMON_WORDS = new String[]{"233","666","大吉大利，晚上吃鸡"};
private static final String[] BOOLEANS = new String[]{"true","false"};

@TabComplete("sendmessage") // 需要处理自动补全的指令
public List<String> sendMessageTabComplete(CommandSender sender, String[] args){
	switch(args.length){
		case 1:
		{
			String prefix = args[args.length - 1];
			return Arrays.stream(COMMON_WORDS).filter(value->value.startsWith(prefix)).collect(Collectors.toList());
		}
		case 2:
		{
			String prefix = args[args.length - 1];
			return Arrays.stream(BOOLEANS).filter(value->value.startsWith(prefix)).collect(Collectors.toList());
		}
		default:
			return Collections.emptyList();
	}
}
```