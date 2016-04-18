## Managering & Monitoring

### Monitoring
对Camel的监控包括三部分内容:
- Network level
- JVM level
- Application level

### 使用JMX监控Camel
Camel暴露的MBean有:
![Camel暴露的MBean](attachment/img/12/camel-mbean.png)

### 应用活动监控
Camel中可通过如下手段来监控应用活动
- Using core logs

- Using custom logging:　这种方式又分为:
	- 自定义日志记录
	
	- 使用Log Component

		```
		from("file://rider/orders")
		.to("log:input)			# 使用Log Component
		.bean(OrderCsvToXmlBean.class)
		.to("log:asXml)
		.to("jms:queue:orders");
		```

	- 使用Log EIP

		```
		from("file://riders/orders")
		.log("We got incoming file ${file:name} containing: ${body}")		#使用Log EIP
		.bean(OrderCsvToXmlBean.class)
		.to("jms:queue:orders");
		```
- Using Tracer: 可以在全局(CamelContext)或路由(Route)上设置Tracer(调用setTracing()方法或创建一个Tracer,并作为Interceptor添加到CamelContext中). 

	```
    Tracer tracer = new Tracer();
    formatter.getDefaultTraceFormatter().setShowBreadCrumb(false);		#定义TracerFormatter
    formatter.getDefaultTraceFormatter().setShowNode(false);
	tracer.setFormatter(formatter);
    ...
    getContext().addInterceptStrategy(tracer);
	```

	

- Using notifications: Camel内部提供了三种时间监听器:
	- LoggingEventNotifier: 当使用日志组件记录时触发
	- PublishEventNotifier: 当事件派发到Camel EndPoint时触发
	- JmxNotificationEventNotifier: JMX事件触发


同时, 我们也可以通过继承EventNotifierSupport实现自定义的EventNotifier

## Managering
