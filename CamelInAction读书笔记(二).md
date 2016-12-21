## Camel 路由

下面是基本EIP介绍:

### Content-Based Route
顾名思义, 基于内容路由.
![CBR](attachment/img/2/content-based-route.png)

```
#Java DSL:
from("jms:incomingOrders")
	.choice()									# CBR
		.when(header("CamelFileName").endsWith(".xml"))
			.to("jms:xmlOrders")
		.when(header("CamelFileName").regex("^.*(csv|csl)$"))
			.to("jms:csvOrders")
		.otherwise()							
			.to("jms:badOrders")
			.stop()  							# otherwise之后停止了, 不再走to逻辑
	.end()
.to("jms:continuedProcessing");					# 路由到不同通道后归一

# Spring DSL
<route>
	<from uri="jms:incomingOrders"/>
		<choice>
			<when>
				<simple>${header.CamelFileName} regex '^.*xml$'</simple>
				<to uri="jms:xmlOrders"/>
			</when>
			<when>
				<simple>${header.CamelFileName} regex '^.*(csv|csl)$'</simple>
				<to uri="jms:csvOrders"/>
			</when>
			<otherwise>
				<to uri="jms:badOrders"/>
				<stop/>
			</otherwise>
		</choice>
	<to uri="jms:continuedProcessing"/>
</route>
```

### Message Filter
![Message-Filter](attachment/img/2/message-filter.png)

```
# Java DSL
from("jms:xmlOrders").filter(xpath("/order[not(@test)]"))
.process(new Processor() {
	public void process(Exchange exchange) throws Exception {
		System.out.println("Received XML order: "
		+ exchange.getIn().getHeader("CamelFileName"));
	}
});

# Spring DSL
<route>
	<from uri="jms:xmlOrders"/>
	<filter>
		<xpath>/order[not(@test)]</xpath>
		<process ref="orderLogger"/>
	</filter>
</route>
```

### Multicasting
![Multicasting](attachment/img/2/multicasting.png)

```
# Java DSL
from("jms:xmlOrders").multicast().to("jms:accounting", "jms:production"); #串行的进行消息拷贝发送

from("jms:xmlOrders").multicast().parallelProcessing().to("jms:accounting", "jms:production");  #并行的进行消息拷贝发
送

from("jms:xmlOrders")
.multicast().stopOnException()
.parallelProcessing().executorService(executor)
.to("jms:accounting", "jms:production");				#当第一个异常出现时, 停止multicasting模式
```

### Recipient List
![Recipient List](attachment/img/2/recipient-list.png)

```
# Java DSL
from("jms:xmlOrders")
.setHeader("customer", xpath("/order/@customer"))
.process(new Processor() {
	public void process(Exchange exchange) throws Exception {
		String recipients = "jms:accounting";
		String customer =
		exchange.getIn().getHeader("customer", String.class);
		if (customer.equals("honda")) {
			recipients += ",jms:production";
		}
		exchange.getIn().setHeader("recipients", recipients);
	}
})
.recipientList(header("recipients"));

# Spring DSL
<route>
	<from uri="jms:xmlOrders" />
	<setHeader headerName="customer">
		<xpath>/order/@customer</xpath>
	</setHeader>
	<process ref="calculateRecipients" />
	<recipientList>
		<header>recipients</header>
	</recipientList>
</route>
```

### WireTap
![WireTap](attachment/img/2/wire-tap.png)

WireTap和Multicasting的区别在于: wireTap对于Tap Destination的消息模式是InOnly异步的, 并不会等待其返回. 

```
# Java DSL
from("jms:incomingOrders")
	.wireTap("jms:orderAudit")       #wireTap
	.choice()						 #CBR
		.when(header("CamelFileName").endsWith(".xml"))
			.to("jms:xmlOrders")
		.when(header("CamelFileName").regex("^.*(csv|csl)$"))
			.to("jms:csvOrders")
		.otherwise()
			.to("jms:badOrders");

# Spring DSL
<route>
	<from uri="jms:incomingOrders"/>
	<wireTap uri="jms:orderAudit"/>
......
```
