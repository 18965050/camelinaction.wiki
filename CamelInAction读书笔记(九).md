## Transaction
Camel中事务提供分为两步:
- route from后面紧跟transacted()方法或&lt;transacted$gt;标签
- 进行事务配置. 

![Recipient List](attachment/img/9/transactional-client-eip.png)

Camel中的事务分为本地事务和全局事务

### Local Transaction
本地事务只能管某个组件内的事务. 比如:
![Recipient List](attachment/img/9/local-transaction-example.png)

JMS事务只能管JMS资源. 如果数据库操作出现了异常. 这个本地事务就管不了了

### Global Transaction
全局事务指的是通过JTA管理的事务. 
![Recipient List](attachment/img/9/global-transaction-example.png)

目前JTA事务提供者有:
- JOTM—http://jotm.ow2.org/xwiki/bin/view/Main/WebHome
- Atomikos—http://www.atomikos.com
- Bitronix—http://www.bitronix.be

### 事务配置
事务传播方式配置:

```
<bean id="required"
class="org.apache.camel.spring.spi.SpringTransactionPolicy">
	<property name="transactionManager" ref="txManager"/>
	<property name="propagationBehaviorName"
	value="PROPAGATION_REQUIRED"/>
</bean>

<camelContext id="camel" xmlns="http://camel.apache.org/schema/spring">
	<route id="partnerToDB">
		<from uri="activemq:queue:partners"/>
		<transacted ref="required"/>   					# 事务,传播方式为PROPAGATION_REQUIRED
		<bean ref="partner" method="toSql"/>
		<to uri="jdbc:myDataSource"/>
	</route>
</camelContext>
```

### 在多个路由中使用事务
事务在多个路由中的行为完全依照事务的传播方式决定. 这点和Spring中的事务传播方式是一致的. 

### 不支持事务组件的事务补偿
Camel组件中支持事务的毕竟是少数(JMS, JDBC等等), 大多数组件并不支持事务. 我们可以通过Exchange的UnitOfWork对象来模拟事务操作

一个Exchange对应一个UnitOfWork, 每个UnitOfWork又可以包括多个Synchronization对象. Synchronization 接口定义如下:
```
public interface Synchronization {
	
	//消息传递成功时触发
    void onComplete(Exchange exchange);

	//消息传递失败时触发
    void onFailure(Exchange exchange);
}
```

![Exchange,UnitOfWork,Synchronization关系](attachment/img/9/exchange-unitofwork-synchronization.png)

一个使用示例如下:
```

public class FileRollback implements Synchronization {

    private static Logger LOG = LoggerFactory.getLogger(FileRollback.class);

    public void onComplete(Exchange exchange) {
        // this method is invoked when the Exchange completed with no failure
    }

    public void onFailure(Exchange exchange) {
        String name = exchange.getIn().getHeader(Exchange.FILE_NAME_PRODUCED, String.class);
        LOG.warn("Failure occurred so deleting backup file: " + name);

        FileUtil.deleteFile(new File(name));
    }

}

from("direct:confirm")
    .process(new Processor() {
        public void process(Exchange exchange) throws Exception {
            // register the FileRollback as Synchronization
            exchange.getUnitOfWork().addSynchronization(new FileRollback());

            // this can be done a bit easier by using:
            // exchange.addOnCompletion(new FileRollback());		#获取我们可以使用onCompletion
        }
    })
    .bean(OrderService.class, "createMail")
    .log("Saving mail backup file")
    .to("file:target/mail/backup")
    .log("Trying to send mail to ${header.to}")
    .bean(OrderService.class, "sendMail")					#这个方法抛出异常, 导致FileRollback.onFailure方法触发
    .log("Mail send to ${header.to}");
```