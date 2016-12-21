## EIP
**本章在第二章的基础上, 又介绍了些常用的EIP**

### Aggregate EIP
![Aggregate EIP](attachment/img/8/aggreate-eip.png)

当我们使用Aggregate EIP时, 需要注意三个配置:
- Correlation identifier: 分组标识符
- Completion condition: 完成条件
- Aggregation strategy: 聚合策略

```
#Java DSL
from("direct:start")
	.log("Sending ${body} with correlation key ${header.myId}")
	.aggregate(
		header("myId"), new MyAggregationStrategy())    			#Correlation identifier和Aggregation strategy
		.completionSize(3)											#Completion condition
	.log("Sending out ${body}")
.to("mock:result");

#Spring DSL
<camelContext xmlns="http://camel.apache.org/schema/spring">
	<route>
		<from uri="direct:start"/>
			<log message="Sending ${body} with key ${header.myId}"/>
			<aggregate strategyRef="myAggregationStrategy" completionSize="3">	#Aggregation strategy和Completion condition
				<correlationExpression>									#Correlation identifier		
					<header>myId</header>
				</correlationExpression>
				<log message="Sending out ${body}"/>
				<to uri="mock:result"/>
			</aggregate>
	</route>
</camelContext>
```

Completion Condition配置:
![Aggregate 完成条件配置](attachment/img/8/aggreate-completion-condition-config.png)

在使用Aggreate EIP时, 聚合的相关信息被保存在Exchange的属性(properties)中:
![Exchange中的Aggregate信息](attachment/img/8/aggreate-exchange-properties.png)

Aggregate中的一些其他配置:
![Exchange中的其他配置](attachment/img/8/aggreate-other-config.png)


Aggregate的存储机制: 默认情况下, Aggregate EIP会将数据保存在内存中, 直到条件满足才会继续下面的流程. 但在此过程中, 如果因为宕机等原因, 则暂存在Aggregate中的数据就会丢失. 因此,Aggregate内部提供了两种存储机制:
- AggregationRepository接口: 用于通用的存储操作. 其实现类MemoryAggregationRepository为默认的存储机制
- RecoverableAggregationRepository接口: 其实现类有HawtDBAggregationRepository (HawtDB是个轻量级的可内嵌的key-value文件数据库)

```java
#Java DSL
AggregationRepository myRepo = new HawtDBAggregationRepository("myrepo", "data/myrepo.dat");

from("file://target/inbox")	
	.log("Consuming ${file:name}")
	.aggregate(constant(true), new MyAggregationStrategy())
		.aggregationRepository(myRepo)
		.completionSize(3)
	.log("Sending out ${body}")
.to("mock:result");

#Spring DSL
<bean id="myAggregationStrategy" class="camelinaction.MyAggregationStrategy"/>
<bean id="myRepo class="org.apache.camel.component.hawtdb.HawtDBAggregationRepository">
	<property name="repositoryName" value="myrepo"/>
	<property name="persistentFileName" value="data/myrepo.dat"/>
</bean>

<camelContext xmlns="http://camel.apache.org/schema/spring">
	<route>
	<from uri="file://target/inbox"/>
		<log message="Consuming ${file:name}"/>
		<aggregate strategyRef="myAggregationStrategy" completionSize="3"
			aggregationRepositoryRef="myRepo">
			<correlationExpression>
				<constant>true</constant>
			</correlationExpression>
		<log message="Sending out ${body}"/>
	</aggregate>
	</route>
</camelContext>
```

RecoverableAggregationRepository的恢复机制:
![RecoverableAggregationRepository 失败处理流程](attachment/img/8/recoverableaggregationrepository-fail-process.png)

![RecoverableAggregationRepository 成功处理流程](attachment/img/8/recoverableaggregationrepository-success-process.png)

示例:
```java
    HawtDBAggregationRepository hawtDB = new HawtDBAggregationRepository("myrepo", "data/myrepo.dat");
    // will recover by default
    hawtDB.setUseRecovery(true);
    // try at most 4 times
    hawtDB.setMaximumRedeliveries(4);
    // send to mock:dead if exhausted
    hawtDB.setDeadLetterUri("mock:dead");
    // have it retry every 3th second
    hawtDB.setRecoveryInterval(3000);

    from("direct:start")
        // do a little logging
        .log("Sending ${body} with correlation key ${header.myId}")
        // aggregate based on header correlation key
        // use class MyAggregationStrategy for aggregation
        // and complete when we have aggregated 3 messages
        .aggregate(header("myId"), new MyAggregationStrategy())
            // use HawtDB as the persistent repository
            .aggregationRepository(hawtDB)
            // and complete when we got 3 messages
            .completionSize(3)
            // do a little logging for the published message
            .log("Sending out ${body}")
            // use a mock to check recovery
            .to("mock:aggregate")
            // force failure to have the message being recovered
            .throwException(new IllegalArgumentException("Damn does not work"))
            // and send it to the mock (not possible, due exception being thrown)
            .to("mock:result");
```

恢复相关信息也会保存在Exchange的Properties中:
![Exchange中的Aggregate 恢复信息](attachment/img/8/aggreate-exchange-recovery-properties.png)

### Splitter EIP
![Splitter EIP](attachment/img/8/splitter-eip.png)

```
#Java DSL
from("direct:start")
	.split(body())		#Body是个集合对象
	.log("Split line ${body}")
.to("mock:split");

#Spring DSL
<route>
	<from uri="direct:start"/>
	<split>
	<simple>${body}</simple>
	<log message="Split line ${body}"/>
	<to uri="mock:split"/>
	</split>
</route>
```

Splitter EIP工作原理:
![Splitter EIP](attachment/img/8/splitter-work-flow.png)

Splitter EIP在Exchange Properties中的信息:
![Splitter Exchange信息](attachment/img/8/splitter-exchange-properties.png)

Splitter EIP可通过Bean来定义Splitter策略. 示例:
```
from("direct:start")
	.split().method(CustomerService.class, "splitDepartments")
	.to("log:split")
	.to("mock:split");
```
Splitter内部有个聚合策略(Aggregate Policy),可以和Aggregate EIP结合使用
![Splitter和Aggregate结合](attachment/img/8/splitter-aggregate-combine.png) 

```
from("direct:start")
	.split(body(), new MyAggregationStrategy())
		.log("Split line ${body}")
		.bean(WordTranslateBean.class)
		.to("mock:split")
	.end()
	.log("Aggregated ${body}")
.to("mock:result");
```

### Route Slip EIP

Route Slip要求有个预先存在的消息头或表达式作为slip对象. 

![Route Slip EIP](attachment/img/8/route-slip-eip.png)

**Route Slip和Recipient List的区别在于: Route Slip是将消息依次传入后面的节点进行处理,不会负责.后面的节点修改的是同一个消息. 而Recipient List将消息复制多份发送到后面的节点,后面每个节点处理的消息不是同一份的. 也就是说: Recipient List效果如同 multicast，routeSliping效果如同 pipeline**

```
template.sendBodyAndHeader("direct:start", "Hello World", "mySlip", "mock:a,mock:c");

from("direct:start")
    .routingSlip(header("mySlip"));
```

slip header可以用bean来操作
```
from("direct:start")
	.setHeader("mySlip").method(ComputeSlip.class)
	.routingSlip("mySlip");
```
也可以使用@RoutingSlip注解

### Dynamic Route EIP
Dynamic Route 和Route Slip的区别在于 Dynamic Route是在运行时确定消息走向, Route Slip是根据slip header确定消息走向的. 

### Load Balancer EIP
![Load Balancer EIP](attachment/img/8/load-balancer-eip.png)

```
#Java DSL
from("direct:start")
	.loadBalance().roundRobin()
	.to("seda:a").to("seda:b")
.end();

from("seda:a")
	.log("A received: ${body}")
	.to("mock:a");

from("seda:b")
	.log("B received: ${body}")
	.to("mock:b");

#Spring DSL
<route>
	<from uri="direct:start"/>
	<loadBalance>
		<roundRobin/>
		<to uri="seda:a"/>
		<to uri="seda:b"/>
	</loadBalance>
</route>

<route>
	<from uri="seda:a"/>
		<log message="A received: ${body}"/>
	<to uri="mock:a"/>
</route>

<route>
	<from uri="seda:b"/>
		<log message="B received: ${body}"/>
	<to uri="mock:b"/>
</route>
```

Load Balancer策略有:
![Load Balancer 策略](attachment/img/8/load-balancer-strategy.png)

自定义LoadBalancer: 可通过继承SimpleLoadBalancerSupport来实现. 