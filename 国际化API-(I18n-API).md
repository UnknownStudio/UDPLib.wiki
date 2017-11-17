UDPL提供了一个简单易用的国际化API，对语言文件进行方便的管理。同时，可以自动识别玩家客户端的语言并发送对应语言的信息。本篇教程讲解如何使用国际化API。

## 通过 Yaml 文件
**资源文件目录结构及内容：**
```
── lang
   ├── en-US.yml
   │   └── example.i18n: Welcome use UDPL I18n API.
   └── zh-CN.yml
       └── example.i18n: 欢迎使用UDPL I18n API。
```
首先需要初始化国际化对象，代码如下：
```java
public class ExamplePlugin extends JavaPlugin{

	public static I18n I18N_FROM_FILE, I18N_FROM_CLASSLOADER;
	@Override
	public void onEnable() {
		// 保存到 DataFolder 并加载
		PluginUtils.saveDirectory(this, "lang", false); // 将插件jar中的lang文件夹保存到插件配置文件夹内
		I18N_FROM_FILE = YamlI18n.fromFile(new File(getDataFolder(), "lang")); // 从文件载入国际化API

		// 从 Jar 包中加载
		I18N_FROM_CLASSLOADER = YamlI18n.fromClassLoader(ExamplePlugin.class.getClassLoader(), "lang/"); // 从 Jar 包中载入国际化API
	}
}
```

* YamlI18n 可以加载文件夹中的语言文件或者是 Jar 包中的内容，**使用文件加载更利于用户自定义语言文件！**

接下来向玩家发送国际化信息，例如：
```java
player.sendMessage(ExamplePlugin.I18N_FROM_FILE.localize(player, "example.i18n"));
player.sendMessage(ExamplePlugin.I18N_FROM_CLASSLOADER.localize(player, "example.i18n"));
```

## 通过 SLang 文件
SLang 是一种更加直观的语言文件：
```
# this is a comment
# the key isn't necessary, it can be zh-CN or others instead
key  |en-US                        |zh-CN
# the value endsWith("∞") will not be trim
test |Test                        ∞|测试
i18n |Welcome use UDPL I18n API.   |欢迎使用UDPL I18n API。
```
你可以通过 `SLangI18n.fromClassLoader(ClassLoader, String path)` 和 `SLangI18n.fromFile(File)` 加载你的 SLang 的 I18n 实现，将会使用 `SLangSpliter` 加载 SLang。你也可以自定义 `分割正则 separator` (`SLangI18n.fromClassLoader(String separator, ClassLoader, String)`)，默认为 `"\\|"`。