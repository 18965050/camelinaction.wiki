## Camel启动流程

![Camel启动流程](attachment/img/13/camel-start-work-flow.png)

- 启动内部服务: 比如启动TypeConverter
- 计算启动顺序
- 路由启动准备
- 启动路由

## Camel启动选项
Camel启动选项既可以配置在CamelContext中, 也可以配置在Route中

![Camel启动选项](attachment/img/13/camel-startup-options.png)

### Stream Caching
这个主要用在异常重发是否缓存流

```
context.setStreamCaching(true);				#CamelContext配置

<camelContext streamCache="true" xmlns="http://camel.apache.org/schema/spring">			#CamelContext配置
</camelContext>

from("jbi:service:http://rider.com/AutoPartService")
	.streamCaching()						#Route配置
	.to("xslt:html-parts.xsl")
	.to("jbi:service:http://rider.com/HtmlService");
```

### Handler Fault
配置是否启动Fault返回给Consumer

### StartupOrder
确定路由的启动顺序

```
from("cxf:bean:inventoryEndpoint")
    .routeId("webservice").startupOrder(3)					#启动顺序
    .to("direct:update")
    .transform().method("inventoryService", "replyOk");

// this is the file route which is started 2nd last
from("file://target/inventory/updates")
    .routeId("file").startupOrder(2)
    .split(body().tokenize("\n"))
        .convertBodyTo(UpdateInventoryInput.class)
        .to("direct:update")
    .end();

// this is the shared route which then must be started first
from("direct:update")
    .routeId("update").startupOrder(1)
    .to("bean:inventoryService?method=updateInventory");
```

### AutoStartup
是否启动

```
from("file://target/inventory/manual")
	.routeId("manual").noAutoStartup()					#是否启动
		.log("Doing manual update with file ${file:name}")
		.split(body().tokenize("\n"))
		.convertBodyTo(UpdateInventoryInput.class)
		.to("direct:update")
	.end();
```

## 在运行时启动或停止路由
有两种方式可以实现启动或停止路由
- 通过CamelContext: CamelContext提供了startRoute()和stopRoute()方法
- 通过RoutePolicy

## 关闭Camel
使用CamelContext的ShutdownStrategy关闭




