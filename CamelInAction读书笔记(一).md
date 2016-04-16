## Camel介绍

### 什么是Camel
Apache是一个集成框架. 其核心是路由构建: 路由规则制定, 比如数据从何而来, 如何处理等等. 

Camel并不要求数据按照指定的格式传输.

Camel并不是ESB(Enterprise Service Bus). 虽然提供有路由, 转换, 编排等功能, 但其本身只是个*集成框架*

### Camel特性
![camel特性](attachment/img/1/camel-features.png)


### Camel消息模型

### Message
Message代表在路由通道中传输的实体对象. 

Message由消息体(Payload), 消息头(Header)和可选的附件组成.

![消息组成](attachment/img/1/message-compose.png)

Message有一个唯一的标识符(MessageId), 用字符串表示

Header是name-value对, name为字符串格式.value可以是任意Java对象.   

Message还有个Fault标识符,用于某些协议或规范(WSDL,JBI)区分是输出消息(output message)还是错误消息(fault message)

### Exchange
Exchange是路由过程中的消息容器. 提供了系统交互的不同方式, 这被称为MEP(Message Exchange Pattern). Exchange包含的消息模式有:
- InOnly: 单向消息(Onw-Way Message). 比如JMS
- InOut: 请求-响应消息(Request-Response Message).

**注意MEP和EIP概念的不同.**

![Exchange组成](attachment/img/1/exchange-compose.png) 


## Camel架构
![Camel架构](attachment/img/1/camel-archetecture.png)

## Camel 概念
### CamelContext
Camel上下文, 包括:

![Camel上下文](attachment/img/1/camel-context.png)
 
这里说明下endpoint,producer和consumer. 
- endpoint: camel 通道接收/发送消息的一个抽象.
![Camel EndPoint](attachment/img/1/camel-endpoint.png)
![EndPoint工作原理](attachment/img/1/endpoint-works.png)


- producer: 针对endpoint可以进行发送和接收消息的抽象实体. 
- consumer: Camel 路由源(即from). Camel中包含两种Consumer:
	- 事件驱动Consumer(Event-Driven Consumer): 在EIP中又称为异步接受者(asynchronous receiver)
	- 轮询Consumer(Polling Consumer): 在EIP中又称为同步接受者(synchronous receiver)
