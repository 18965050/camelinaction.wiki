## 并发和扩展

### parallelProcessing
parallelProcessing使用线程池来进行处理, 默认活动线程数为10个. 

### 使用自定义线程池
```
threadPool = Executors.newCachedThreadPool();

from("file:target/inventory?noop=true")
    .log("Starting to process big file: ${header.CamelFileName}")
    .split(body().tokenize("\n")).streaming().executorService(threadPool)
        .bean(InventoryService.class, "csvToObject")
        .to("direct:update")
    .end()
    .log("Done processing big file: ${header.CamelFileName}");

from("direct:update")
    .bean(InventoryService.class, "updateInventory");
```

### 使用SEDA
```
from("file:target/inventory?noop=true")							#这个route使用的是一个线程
    .log("Starting to process big file: ${header.CamelFileName}")
    .split(body().tokenize("\n")).streaming()
        .bean(InventoryService.class, "csvToObject")
        .to("seda:update")
    .end()
    .log("Done processing big file: ${header.CamelFileName}");

from("seda:update?concurrentConsumers=20")						#这个route使用的是20个线程
    .bean(InventoryService.class, "updateInventory");
```

### ThreadPoolProfile
ThreadPoolProfile用于配置线程池的特性. 
![ThreadPoolProfile配置](attachment/img/10/thread-pool-profile.png)

```
#Java DSL
ExecutorServiceStrategy strategy = context.getExecutorServiceStrategy();
ThreadPoolProfile profile = strategy.getDefaultThreadPoolProfile();			#默认线程池配置
profile.setMaxPoolSize(50);

ThreadPoolProfile custom = new ThreadPoolProfileSupport("bigPool");			#自定义线程池配置
custom.setMaxPoolSize(200);
context.getExecutorServiceStrategy().registerThreadPoolProfile(custom);

#Spring DSL
<camelContext id="camel" xmlns="http://camel.apache.org/schema/spring">
	<threadPoolProfile id="myDefaultProfile"								#默认线程池配置
	defaultProfile="true"
	maxPoolSize="50"/>

	<threadPoolProfile id="myDefaultProfile"								#自定义线程池配置
	maxPoolSize="200"/>
	...
</camelContext>

.split(body().tokenize("\n")).streaming().executorServiceRef("bigPool")		#使用自定义线程池
	.bean(InventoryService.class, "csvToObject")
	.to("direct:update")
	.end()
```

### 使用ThreadPoolBuilder创建线程池
虽然JDK5 提供了ExecutorService的创建方式. 但Camel中提供了ThreadPoolBuilder,便于更方便的创建线程池并绑定到CamelContext中. 

```
#Java DSL
ThreadPoolBuilder builder = new ThreadPoolBuilder(context);
ExecutorService myPool = builder.poolSize(5).maxPoolSize(25).maxQueueSize(200).build("MyPool");

#Spring DSL
<camelContext xmlns="http://camel.apache.org/schema/spring">
<threadPool id="myPool" threadName="Cool"
poolSize="5" maxPoolSize="15" maxQueueSize="250"/>

	<route>
	<from uri="direct:start"/>
	<to uri="log:start"/>
	<threads executorServiceRef="myPool">
	<to uri="log:hello"/>
	</threads>
	</route>
</camelContext>
```

### 使用ExecutorServiceStrategy创建线程池
ExecutorServiceStrategy已经被绑定到CamelContext中了, 并提供了很多方法用于线程池的创建. 

### 在EIP中使用并发
很多EIP适合使用多线程并发的方式处理, 包括:
![适合并发的EIP](attachment/img/10/eip-suitable-for-concurrent.png)


### Camel线程模型
- 异步单线程调用
	- 模型:
		![异步单线程调用](attachment/img/10/async-one-thread-call.png)
	- 优缺点:
		![异步单线程调用优缺点](attachment/img/10/async-one-thread-call-pro-con.png)

- 同步单线程调用
	- 模型:
		![异步单线程调用](attachment/img/10/sync-one-thread-call.png)
	- 优缺点:同异步单线程调用

- 异步多线程调用
	- 模型:
		![异步单线程调用](attachment/img/10/async-multi-thread-call.png)
	- 优缺点:
		![异步多线程调用优缺点](attachment/img/10/async-multi-thread-call-pro-con.png)

- 同步多线程调用
	- 模型:
		![异步单线程调用](attachment/img/10/sync-multi-thread-call.png)
	- 优缺点:
		![同步多线程调用优缺点](attachment/img/10/sync-multi-thread-call-pro-con.png)

### 使用并发Client API
Camel中的ProducerTemplate类, 提供了很多并发操作方法:
![ProducerTemplate并发操作方法](attachment/img/10/producertemplate-method-1.png)