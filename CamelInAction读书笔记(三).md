## Data Transform
在Camel中, 数据转换发生在如下6个方面:
![数据转换发生情况](attachment/img/3/data-transform-happens.png)

### Message Transfer EIP
![Message Transfer](attachment/img/3/message-transfer.png)

Camel对此EIP提供了三种实现方式:
- 通过Processor
- 通过bean
- 通过&lt;transform&gt;标签

### Content Enricher EIP
![Content Enricher](attachment/img/3/content-enricher.png)

Camel针对此EIP提供了两种操作
- pollEnrich: 作为consumer来获取第三方消息并进行合并
- enrich: 作为producer请求发送到第三方, 接收响应消息并进行合并

### DataFormat
Camel中提供了DataFormat接口,也可用于数据转换. 
![Data Format](attachment/img/3/data-format.png)

Camel中默认提供的DataFormat实现:
![默认DataFormat-1](attachment/img/3/default-data-format-1.png)
![默认DataFormat-2](attachment/img/3/default-data-format-2.png)

### TypeConverter内部机制
Camel内部有个TypeConverterRegistry接口, 用于在应用启动时注册所有的TypeConverter. Converter发现由org.apache.camel.impl.converter.AnnotationTypeConverterLoader类扫描每个包下 META-INF/services/org/apache/camel/TypeConverter文件(此文件定义需要扫描的包). 在这些包下扫描所有已@Converter注解的类和方法并进行注册. 

如果需要明确指明转换类型, 可以通过RouteDefinition.convertBodyTo()方法明确说明
```
from("file://riders/inbox")
	.convertBodyTo(String.class)  		#明确说明需要转换为String类型
	.to("activemq:queue:inbox");
```


