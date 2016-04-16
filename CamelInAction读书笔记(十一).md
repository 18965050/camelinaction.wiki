## Custom Component
比较方便的一种方式是通过Maven Archetype来实现. 
```
mvn archetype:create \
	-DarchetypeGroupId=org.apache.camel.archetypes \
	-DarchetypeArtifactId=camel-archetype-component \
	-DarchetypeVersion=2.5.0 \
	-DgroupId=camelinaction.component \
	-DartifactId=custom
```
, 这样生成的目录结构为:
```
custom
|-- pom.xml
|-- ReadMe.txt
`-- src
|-- main
| |-- java
| | `-- camelinaction
| | `-- component
| | |-- HelloWorldComponent.java
| | |-- HelloWorldConsumer.java
| | |-- HelloWorldEndpoint.java
| | `-- HelloWorldProducer.java
| `-- resources
| |-- log4j.properties
| `-- META-INF
| `-- services
| `-- org
| `-- apache
| `-- camel
| `-- component
| `-- helloworld
`-- test
`-- java
`-- camelinaction
`-- component
`-- HelloWorldComponentTest.java
```
如果我们要创建的Component为MyComponent, 则可将上面的文件重命名为:
```
src
`-- main
|-- java
| `-- camelinaction
| `-- component
| |-- MyComponent.java
| |-- MyConsumer.java
| |-- MyEndpoint.java
| `-- MyProducer.java
| `-- resources
	| |-- log4j.properties
	| `-- META-INF
		| `-- services
			| `-- org
				| `-- apache
					| `-- camel
						| `-- component
							| `-- mycomponent
|`-- test
	|`-- java
		|`-- camelinaction
			|`-- component
				|`-- MyComponentTest.java
```
下面的步骤为:
- 修改  /META-INF/services/org/apache/camel/component/mycomponent的内容

	```
	class=camelinaction.component.MyComponent
	```
- 实现Component, EndPoint, Consumer和Producer
![实现相应的类](attachment/img/10/implements-component-endpoint-consumer-producer.png)

## 自定义拦截器
Camel中提供了InterceptStrategy,可用于对Processor的拦截. 此接口定义如下:
```
public interface InterceptStrategy {
    Processor wrapProcessorInInterceptors(CamelContext context, ProcessorDefinition<?> definition, 
                                          Processor target, Processor nextTarget) throws Exception;
}
```

![单个InterceptorStrategy](attachment/img/10/one-interceptorstrategy.png)

**注意: InterceptorStrategy会对每个Processor进行拦截处理**

InterceptorStrategy可通过
```
context.addInterceptStrategy(new MyInterceptor());
```
添加到CamelContext中. 

如果存在多个InterceptorStrategy, 则调用方式变为:
![多个InterceptorStrategy](attachment/img/10/multi-interceptorstrategy.png)