UDPL提供了一个简单易用的国际化API，对语言文件进行方便的管理。同时，可以自动识别玩家客户端的语言并发送对应语言的信息。本篇教程讲解如何使用国际化API。

首先需要初始化国际化对象，代码如下：
```java
public class ExamplePlugin extends JavaPlugin{

	public static I18n I18N;
	@Override
	public void onEnable() {
		PluginUtils.saveDirectory(this, "lang", false); // 将插件jar中的lang文件夹保存到插件配置文件夹内
		I18N = new SimpleI18n(new File(getDataFolder(), "lang")); // 载入国际化API
	}
}
```
然后要编写语言文件，例如`lang/zh-CN.yml`文件：
```yaml
example:
  i18n: 欢迎使用UDPL I18n API。
```

再例如`lang/en-US.yml`文件：
```yaml
example:
  i18n: Welcome use UDPL I18n API.
```

接下来向玩家发送国际化信息，例如：
```java
player.sendMessage(ExamplePlugin.I18N.localize(player, "example.i18n"));
```