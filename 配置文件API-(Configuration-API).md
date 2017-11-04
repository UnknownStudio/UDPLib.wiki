UDPL提供了一些比较好用的配置文件包装类，本篇教程将学习如何使用配置文件API。
## ConfigurationHelper
UDPL中实现了可以自动识别文件编码的配置文件包装类，仅需使用`ConfigurationHelper.loadConfiguration(File file)`方法就可以快速的创建一个自动解码的配置文件。

## ConfigurationHandler
`ConfigurationHandler`类可以快速的载入配置文件，使用也十分方便和简单，首先我们需要创建一个配置文件类：
```java
public class ExampleConfig extends ConfigurationHandler{
	
	@ConfigItem("text") // 配置文件的键
	public String example;
	
	// 如果没有@ConfigItem注解，就将字段名作为配置文件的键
	public boolean enableExample = true; // 设置字段的默认值为true

	public ExampleConfig(File file) {
		super(file);
	}

}
```
然后编写对应的配置文件`config.yml`：
```yaml
text: "text"
enableExample: false
```
最后载入配置文件：
```java
public class ExamplePlugin extends JavaPlugin{

	public static ExampleConfig CONFIG;
	
	@Override
	public void onLoad() {
		saveDefaultConfig();
		CONFIG = new ExampleConfig(new File(getDataFolder(),"config.yml"));
		CONFIG.reload(); // 第一次要初始化配置文件
	}
}
```