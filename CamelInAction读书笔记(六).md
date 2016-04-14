## Testing
Camel测试框架对JUnit进行的封装, 包括两部分组件:
![Camel测试套件](attachment/img/6/camel-test-kit.png)

### Camel JUnit Extension
![Camel JUnit扩展类](attachment/img/6/camel-junit-extension-classes.png)

- CamelTestSupport: Java DSL测试

- CamelSpringTestSupport: Spring DSL测试

Camel Properties Component和Spring Properties PlaceHolder区别:有时候,我们会通过属性文件来区分不同的运行环境(开发, 测试, 生产等等).Camel中支持两种属性文件配置: Camel自提供的和Spring中的. 前者不仅可以在Sping DSL中使用, 也可以Java DSL中使用. 后者只能在Spring DSL中使用. 前者使用{{}}表示变量, 后者使用${}表示变量.

### Mock
Camel提供了MockEndPoint用于Mock对象创建.
![MockEndPoint 方法](attachment/img/6/mockendpoint-methods.png)

![MockEndPoint 其他方法](attachment/img/6/mockendpoint-additional-methods.png)

模拟component的方法:
![MockEndPoint 模拟component方法](attachment/img/6/mockendpoint-mock-real-component.png)

模拟异常:Camel模拟异常有三种方式:
- 通过Processor: 
	
	```
    errorHandler(defaultErrorHandler()
            .maximumRedeliveries(5).redeliveryDelay(1000));

    onException(IOException.class).maximumRedeliveries(3)
            .handled(true)
            .to("mock:ftp");

    from("direct:file")
            // simulate an error using a processor to throw the exception
            .process(new Processor() {
                public void process(Exchange exchange) throws Exception {
                    throw new ConnectException("Simulated connection error");
                }
            })
            .to("mock:http");
	```

- 通过Mock:

	```
    MockEndpoint http = getMockEndpoint("mock:http");
    http.whenAnyExchangeReceived(new Processor() {
        public void process(Exchange exchange) throws Exception {
            exchange.setException(new ConnectException("Simulated connection error"));
        }
    });
	```

- 通过Interceptor:

有时候,我们模拟不出MockEndPoint或比较麻烦, 这时可以考虑使用NotifyBuilder.

```
from("jms:queue:quotes").to("bean:quotes");

NotifyBuilder notify = new NotifyBuilder().whenDone(1).create();
 
boolean done = notify.matches(10, TimeUnit.SECONDS);
assertTrue("Should be done", done);
```

![NofifyBuilder 方法](attachment/img/6/notifybuilder-methods.png)