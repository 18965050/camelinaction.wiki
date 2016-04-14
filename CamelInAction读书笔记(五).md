## 错误处理

### 错误分类
Camel中错误可以分为两类: 可恢复错误(irrecoverable error)和不可恢复错误(recoverable error). 

前者可通过Camel Exchange的setException()和getException()方法访问; 后者可通过Message的setFault()方法访问

![Camel错误分类](attachment/img/5/camel-error-types.png)

### Camel对于Exception(irrecoverable error)的处理
Camel内部提供了5中对Exception的处理方式. 其中, DefaultErrorHandler是默认方式; 前三种方式继承RedeliveryErrorHandler,也就是说前三种方式是可以重试的.

![Camel异常处理器](attachment/img/5/camel-exception-handlers.png)

- DefaultErrorHandler: 默认处理方式为: (1) 不重试; (2) 抛出异常给调用者

- DeadLetterChannel: DeadLetterChannel使用Dead Letter Channel EIP.见下:
	![Dead Letter Channel](attachment/img/5/dead-letter-channel.png)

	默认情况下, DeadLetterChannel不会抛出异常, 只会将异常放入Dead Letter队列中. 可通过

	```
	Exception e = exchange.getProperty(Exchange.CAUSED_EXCEPTION,Exception.class);
	```

	来获取此异常

- TransactionErrorHandler: 构建在DefaultErrorHandler之上并提供事务支持

- NoErrorHandler: 关闭异常处理

- LoggingErrorHandler: 使用日志组件(Log4j, commons-log等)进行异常记录

### Redelivery 
前面说了,对于Exception的前三种处理器是支持重试的,他们继承了RedeliveryErrorHandler类. 重试包括的特性有:
![重试特性](attachment/img/5/redelivery-features.png)

每个特性介绍如下:

- 重试策略(Redelivery Policy):
![重试配置-1](attachment/img/5/redelivery-config-1.png)
![重试配置-2](attachment/img/5/redelivery-config-2.png)

- 范围(Scope): Camel支持全局(CamelContext)和路由(Route)的异常处理器
- 
	```
	# Java DSL配置
	errorHandler(defaultErrorHandler()					#全局异常处理器
	.maximumRedeliveries(2)
	.redeliveryDelay(1000)
	.retryAttemptedLogLevel(LoggingLevel.WARN));

	from("file://target/orders?delay=10000")			
	.beanRef("orderService", "toCsv")
	.to("mock:file")
	.to("seda:queue.inbox");

	from("seda:queue.inbox")
	.errorHandler(deadLetterChannel("log:DLC")			#路由异常处理器
	.maximumRedeliveries(5).retryAttemptedLogLevel(LoggingLevel.INFO)
	.redeliveryDelay(250).backOffMultiplier(2))
	.beanRef("orderService", "validate")
	.beanRef("orderService", "enrich")
	.to("mock:queue.order");

	#Spring DSL配置
	<bean id="orderService" class="camelinaction.OrderService"/>
	<camelContext id="camel" errorHandlerRef="defaultEH"     #全局异常配置
	xmlns="http://camel.apache.org/schema/spring">
		<errorHandler id="defaultEH">
		<redeliveryPolicy maximumRedeliveries="2" redeliveryDelay="1000"
		retryAttemptedLogLevel="WARN"/>
		</errorHandler>
	
		<errorHandler id="dlc"
		type="DeadLetterChannel" deadLetterUri="log:DLC">
		<redeliveryPolicy maximumRedeliveries="5" redeliveryDelay="250"
		retryAttemptedLogLevel="INFO"
		backOffMultiplier="2" useExponentialBackOff="true"/>
		</errorHandler>
	
		<route>
			<from uri="file://target/orders?delay=10000"/>
			<bean ref="orderService" method="toCsv"/>
			<to uri="mock:file"/>
			<to uri="seda:queue.inbox"/>
		</route>
	
		<route errorHandlerRef="dlc">					#路由异常配置
			<from uri="seda:queue.inbox"/>
			<bean ref="orderService" method="validate"/>
			<bean ref="orderService" method="enrich"/>
			<to uri="mock:queue.order"/>
		</route>
	</camelContext>
	```

- 异常策略(Exception Policy): Camel中,异常策略是通过RouteDefinition.onException()方法来实现的. 此方法会对异常堆栈进行从根源匹配, 找到第一个匹配的异常, 然后进行异常处理.

	```
	#异常堆栈
	org.apache.camel.RuntimeCamelException (wrapper by Camel)
		+ com.mycompany.OrderFailedException
			+ java.net.ConnectException	
			
	onException(OrderFailedException.class).maximumRedeliveries(3);   #OrderFailedException异常匹配. 会重试3次
	onException(ConnectException.class).maximumRedeliveries(10);	#这种情况下, ConnectException异常匹配, 会重试10次

	#Gap 检查
	org.apache.camel.OrderFailedException
		+ java.io.FileNotFoundException
	
	onException(ConnectException.class)
		.maximumRedeliveries(5);
	onException(IOException.class)
		.maximumRedeliveries(3).redeliveryDelay(1000);  #是FileNotFoundException的父类,Gap为1. 但由于先匹配, 因此会使用此异常策略
	onException(Exception.class)
		.maximumRedeliveries(1).redeliveryDelay(5000);  #是OrderFailedException的父类, Gap也为1. 由于后匹配, 不会使用此异常策略
	```

	Camel中还提供了另一种异常处理策略: doTry(), doCatch, doFinally(). 这种方式显得更为直观,但和onException()方法相比,这种方式只能使用在路由上, 不能使用在全局上. 
	
	```
	public void configure() {
		from("mina:tcp://0.0.0.0:4444?textline=true")
		.doTry()
			.process(new ValidateOrderId())
			.to("jms:queue:order.status")
			.process(new GenerateResponse());
		.doCatch(JmsException.class)
			.process(new GenerateFailureResponse())
		.end();
	}	
	``` 

	onException()方法捕获异常后如果需要处理, 使用handler(true)方法. 如果忽略此异常, 使用continue(true)方法

	异常捕获后, 会被存放在Exchange的properties中:
	![Exchange Properties中的异常信息](attachment/img/5/exchange_properties_error_info.png)

- 其他错误处理策略
	- onWhen(): 更细粒度的异常处理

		```
		onException(HttpOperationFailedException.class)
		.onWhen(bean(MyHttpUtil.class, "isIllegalData"))
		.handled(true)
		.to("file:/acme/files/illegal");
		```

	- onRedeliver(): 错误重试时可以做什么事
	
		```
		errorHandler(defaultErrorHandler()
		.maximumRedeliveries(3)
		.onRedeliver(new MyOnRedeliveryProcessor());

		onException(IOException.class)
		.maximumRedeliveries(5)
		.onRedeliver(new MyOtherOnRedeliveryProcessor());
		```

	- retryWhile(): 用于在重试时的控制

		```
		public class MyRetryRuleset {
			public boolean shouldRetry(
			@Header(Exchange.REDELIVERY_COUNTER) Integer counter,
			Exception causedBy) {
				...
			}
		}

		onException(IOException.class).retryWhile(bean(MyRetryRuletset.class));
		```