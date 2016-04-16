## Components
![Component位置](attachment/img/7/component-position.png)

**这章内容主要是对常用的Component进行介绍, Camel官网中有详细的使用介绍, 因此这里简要的列出了下.**

### CamelContext添加Component
component添加到Camel中有两种方式:
- 通过CamelContext.addComponent(name,component)方法
- 自动扫描 META-INF/services/org/apache/camel/component 目录下的文件, 并添加
	![Component自发现机制](attachment/img/7/component-autodiscover.png)

### File 和FTP Component

File Component的一些基本参数设置:
![File Component基本参数](attachment/img/7/file-component-base-param.png)

FTP Component继承File Component所有的特性和属性. 另外还有些自身的参数设置:
![FTP Component基本参数](attachment/img/7/ftp-component-base-param.png)

### JMS Component
![JMS Component基本参数](attachment/img/7/jms-component-base-param.png)


### CXF Component
![CXF Component基本参数](attachment/img/7/cxf-component-base-param.png)

### MINA Component
![MINA Component基本参数](attachment/img/7/mina-component-base-param.png)

### JDBC和JPA Component (略)

### Direct, SEDA和VM Componnet
Direct用于同步消息. SEDA和VM用于异步消息. SEDA和VM的区别在于SEDA支持同一CamelContext中的消息路由, 而VM更广泛些, 支持同一VM的消息路由. 

SEDA和VM Component支持的一些参数:
![MINA Component基本参数](attachment/img/7/seda&vm-component-base-param.png)

### Timer和Quartz Component
![Timer Component基本参数](attachment/img/7/timer-component-base-param.png)

![Quartz Component基本参数](attachment/img/7/quartz-component-base-param.png)
