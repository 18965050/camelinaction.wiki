## 使用Bean
**应优先考虑使用Bean替代Processor, 因为Bean是Camel独立的**

### Service Activator EIP
![Service Activator](attachment/img/4/service-activator.png)

### Registry
Camel内部有个 *org.apache.camel.spi.Registry* 接口, 用于查找Bean并返回给请求者.
![Camel Registry](attachment/img/4/camel-registry.png)

Camel内部提供的Registry实现有:
![Camel Registry](attachment/img/4/camel-registry-realization.png)


Camel Bean调用原理流程:
![Bean选择原理](attachment/img/4/camel-bean-select-principle.png)

### Camel Bean方法选择策略
![方法选择策略-1](attachment/img/4/method-select-rule-1.png)
![方法选择策略-2](attachment/img/4/method-select-rule-2.png)

1. Camel消息头是否有CamelBeanMethodName key, 如果有, 直接跳到步骤5
2. 方法是否被明确指明, 如果是, 跳至步骤5
3. Bean是否可使用Camel TypeConverter机制转换成Processor, 如果是,则转换为Processor处理
4. 消息体是否为BeanInvacation实例. 如果是, 直接调用invoke()方法处理
5. 继续到步骤6
6. 如果方法名明确,是否至少有一个方法匹配. 如果否, 抛出MethodNotFoundException. 否则
7. 判断是否只有一个方法使用@Handler注解. 如果是, 则此方法被选中 . 否则
8. 判断是否只有一个方法使用Camel参数绑定注解. 比如@Body, @Header等等. 如果是, 则此方法被选中 . 否则
9. 判断在Bean的所有方法中, 是否存在只有一个的单参数方法. 如果是, 则此方法被选中 . 否则
10. 选择一个最佳匹配方法. 如果能选到, 则此方法被选中 . 否则
11. 抛出AmbigiousMethodCallException


### Bean参数绑定
- 单参数绑定:
此方法参数会作为消息的In Body
![单参数绑定](attachment/img/4/method-single-param-bind.png)

- 多参数绑定:
![多参数绑定](attachment/img/4/method-multi-param-bind.png)

方法多参数情况下, 参数分为:
- Camel内建类型: 如下
	![Camel内建类型](attachment/img/4/method-multi-param-buildin-types.png)

- Camel 注解: 如下
	![Camel注解](attachment/img/4/camel-annotations.png)

- Camel语言注解(这个用的比较少): 如下
	![Camel语言注解](attachment/img/4/camel-language-annotations.png)