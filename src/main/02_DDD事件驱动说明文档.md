# DDD 事件驱动说明文档（含招聘 4.0 事件通信实现）

> Spring Cloud Stream 深度定制：统一消息路由、消息持久化、租户隔离、死信队列

> 来源照片：2024-11-01 083026 ~ 2024-11-01 083202（共 15 张）· 由 OCR 结果整理，已按规则纠错并去除界面元素

---

<!-- 来源：2024-11-01 083026#IMG_5982.JPG -->

DDD

DDD事件驱动说明文档

计文档

DDD 事件驱动说明文档

更新于2024-09.1818:33浏览人数：31可读用户点赞

183浏览人数31可读用户

本文档尚未设置作者，为保障文档规范性建议设置作者，同时也方便接收文档打赏。

初始化说明文档

2021.09.24

2021.09.26增加技术方案

更新文档内容，对齐到最新内容以及部分格式修改

2024.04.17

事件驱动作为微服务间通信的一种方式，基于领域驱动设计，对相关技术方案实现，相关代码规范进行说明。

### 2.技术方案

#### 2.1技术选型

采用spring cloud stream作为底层支持技术之一，以实现跨进程（或者说跨服务）间通信。

Spring cloud stream具有高度依赖配置，代码量低，高度抽象，底层无关等特点。可实现与底层MQ实现解耦的目的（目前，支持RabbitMQ，Kafka，RocketMQ等），可扩另外，采用Spring内置的ApplicationEvent消息机制作为进程内通信的基础。（注：已取消，后续统一采用SpringCloud Stream）

#### 2.2技术介绍

个Function。生产者一般

是Supplier 函数对象，消费者可以是consumer函数对象或者一元的Function函数对象（需要注意的是一元的 Function函数对象会在处理完接受到事件之后将事件继续分发出去）。当然，光有一个函数对象是不行的，前面的章节说过 Spring Cloud Stream是一个高度依赖配置的组件。故而，需要将Function对象在配置文件中声明出来才能成为真

正的消费者和生成者。

如下是一个 Spring Cloud Stream的简单配置，可以看到从第16行开始到21行的spring.cloud.stream，bindings配置属性，配置了两个Function，consumer-in-8和

<!-- 来源：2024-11-01 083034#IMG_5983.JPG -->

如下是个Spring Cloud Stream的简单配置，可以看到从第16行开始到21行的 spring.c1oud.stream，bindings 配置属性，配置了两个Function，consumer-in-8和in和out分别指出Function对象是输入的还是输出的。最后一个e代表输入输出的参数个数，e表示一

spring:

cloud:

stream:

binders:

local-rabbit:

type:rabbit

environment:

spring:

rabbitmq:

host:x.x.x.x

port:yyyy

username:abc

password:******

virtual-host: /host_name

bindings!

demoConsumer-in-0:

binder: local-rabbit

destination:demo.message

demoSupplier-out-0:

binder:local-rabbit

destination: exam.message

此外，Spring Cloud Stream可以实现功能组合，统一路由（只前接收）等功能。

#### 2.3实现方案

从设计模式中发布与订阅模式的观点出发，领域内每个服务都是本主题的发布者，是另一个主题的订阅者。订阅者等待发布者推送事件。而发布者只管发布事件即可。下图是事

件驱动的设计方案。

事件发布器

发送失败重新发送

主题一处理器

主机二处理器

<!-- 来源：2024-11-01 083042#IMG_5984.JPG -->

事件发布器

事仁电计

服务C

下面介绍一下图中，各个组件的功能以及落地实现。

#### 2.3.1服务统一接收中间路由

使整体更加内聚，同时减少余的代码。

具体实现：

统一接收中间路由由三个方面功能组成，统一接收、路由转发（特指服务进程内转发）以及内容协商。

·统一接收由SpringCloudStream提供的多主题订阅功能实现。具体做法如下：

spring:

cloud:

stream:

#省略其它内容

bindings:

consumer-in-0:

binder:local-rabbit

destination:demo1.message,demo2.message

在spring.cloud.stream.bindings.<function-name>，destination 配置中，给统一入口Function对象指定多个监听目的地（或者说主题），它们之间以英文逗号（隔开。如此，指定的Function对象就可以同时监听多个事件源的事件。

·路由转发借助领域事件EventDomainEvent的事件type字段以及Spring自带的ApplicationEvent功能实现。具体做法如下：

@Bean

pubIic Consumer EventDTo JsonNode demaConsumer

return (event)-)

logger.debug（“收到事件：{），event）

if (contentTypeRegistry.isRegister(event.getType

Object value -mapper readValue(event getData().tostring

contentTypeRegistry getTargetClass event getType（）))

通过Spring自带的事件订阅机制将收到的事件转发出去

publisher publishEvent (value)

catch (IOException e)

logger.erron（转发事件异常：（）

e.getMessage()

logger.warn（“接收制内容无法识别的事件：（）”

logger.warn（接收内容

event.getData(

<!-- 来源：2024-11-01 083047#IMG_5985.JPG -->

声明为JsonNode 是为兼答所有的领域事件。demoConsumer接收到所有领域事件之后，会将领域事件的载体抽离出来，并转换成功

纳数声明中返回值类型是

台适的对象之后通过Spring的事件发布机制转发给本服务的消费者。那么如何将JsonNode转成原来的载体类型呢？这就要依赖下面的内容协商了，

内容协商负责将领域事件中事件载体转换成适当的POJO对象。

注册映射关系。你可能会问是不是要自己手动注册映射关系？其实不然，我们同时提供一套注解和注解扫描工具，可以完成自动注册映射关系。

@EventContentMapper：作用在POJO类上，将该POJO类与相应的领域事件类型建立起映射关系。

·@EventContentMapperScan：启动@EventContentMapper扫描的注解，指定在某个类路径下进行扫描。

@EventContentMapperScans：是@EventContentMapperScan的加强版可以同时指定多个类路径。

统一发送出口的目的与统一接收路由一样，都是为了提高内聚性，降低耦合度，减少余代码。publishToExterna1是发布事件到服务外的接口，但是它并不直接将事件发布出去，而是将事件放到缓冲池（也即messagesPoo1）中。demoSupplier函数对象异步从缓冲池中获取事件，并转发出去。

无界阻塞优先级队列

private static BlockingQueue-DomainEvent-Pe

messagesPool F new PriorityBlockingQueue

comparlng(DomainEvent:getId)

public boolean publishToExternal(Object rowEvent

DomainEvent message

if (rowEvent instanceof DomainEvent)

(DomainEvent-7=)rowEvent

message-

else

若不是DomainEvent对象则进行封装

message -DomainEventBuilder.withData(rowEvent) build(

return messagesPool.offer(message

demoSupplier()

public Supplier-Message<?>-

return

trY

logger.trace（Demo生产者开始生产）

若无消息则限寿

DomainEvent-7e domainEvent = messagesPool.take

domainEvente messagesPool take

loggerdebug（Demo生产的内容

domainEvent)

return.MessageBuilder withPayload domainEvent)build

catch.(InterruptedException e

logger.error(e getMessagel

return null

<!-- 来源：2024-11-01 083054#IMG_5986.JPG -->

件月上常友送出去。对于没有发送成功的事件，必须自动进行重试，保证事件一定要发送出去。发送成功之后还必须更新审计信息，将该

事件标记为已发送。那么使用 springcloud stream如何做到这些呢？

Spring Cloud Strean 有一个隐藏的扩展点。ChannelInterceptor 是 Spring cloud stream 发送事件的拦截器（功能有点类似于 Spring Mvc 中的HandierInterceptor ）。它有如下的几个回调函数。

Message? preSend Message?> message,MessageChannel channel

message,MessageChannel channel boolean sent

void afterSendCompletion(Message-?>

message,MessageChannel channel

boolean sent, CNullable Exception ex

Message<?>

postReceive(Message?-message,MessageChannel channel

void afterReceiveCompletion(@Nullable Messages?

Exception

preSend：事件发送前回调

postSend：事件发送后回调

afterSendCompletion：事件发送后回调，不管是否发生异常

preReceive：事件接收前回调

postReceive：事件接收后回调

afterReceiveCompletion：事件接收后回调，不管是否发生异常

如此，我们可以channelInterceptor 的after SendCompletion回调函数进行一些审计的工作。当 sent 为true和ex为空时，可以修改事件的审计信息标记为已发送。如果条件

不满足，那么将事件重新进行发送。

ChannelInterceptor的注册是一件比较麻烦的事情，它必须通过MessageChanne1Configurer的configureInputchannel方法进行注册。同时，还要将

Stream不想给人扩展吧）。下面是一段示例代码。

@Configuration

public class BinderExtendConfiguration

@Bean

public AuditMessageChannelConfigurer auditMessageChannelConfigurer(EventPublisher publisher

return new AuditMessageChannelconfigurer(publisher)

@Bean

oPrimary

public CompositeMessageChannelConfigurer primaryCompositeMessageChannelconfigurer

MessageConverterConfigurer messageConverterConfigurer

nelConfigurer auditMessageChannelConfigurer

Auditnessageo

List-MessageChannelconfigurerx configurerList -new ArrayList

configurerList.add (auditMessageChannelconfigurer

configurerList.add messageConverterConfigurer

return new CompositeMessageChannelConfigurer(configurerList

urerlconfigurerLis

<!-- 来源：2024-11-01 083100#IMG_5987.JPG -->

领域事件归属于领域对象，即与聚合根概念相似，定义规范说明如下：

领域事件的成员变量可同步于聚合根，即可与聚合根的成员变量保持一致

领域事件可存在get/set方法。领域事件本身无过多的领域业务，可看成领域内部的数据载体

领域事件生成方式建议由聚合根生成，如 public xxxEvent createxxxEvent（）

领域事件类命名以xxxxxEvent结尾。

### 2.数据传递定义规范

由于领域事件与聚合根的定位保持一致，都是领域内部生成，所以禁止将领域对象暴露出去作为通信使用，故因而需要assembler对领域对象进行数据转换，转

换成能够用于传输的数据对象（即DTO）。

为了区别 DTO 并进行分类，事件相关的 DTO 以 PubDTO / SubDTO 结尾，即xxxxxPubDTO表示用于发布的事件数据对象，xxxxSubDTO 表示用于订阅的事件数据对象。

·所有的PubDTO都存放在infrastructure-api模块中，并以com.duoyi.zhaopin.infrastructure.api.服务名]，领域上下文名）msg作为包，并将 subDTO继承PubDTO大致步骤如下：

1.由聚合根于Domain}ApplicationService 创建领域事件xxxEvent

2.由（Domain）ApplicationService 调用（Domain）EventPublisher 进行事件发布

3.由（Domain}EventPublisher 调用（Domain）Assembler 对领域事件xxxEvent 进行数据转换，转换成xxxPubDTO；接着调用技术底层EventPublisher 的相关方法（publishToExterna1 对外发布，publishToInternal 对外发布）进行事件发布

1.定义xxxSubDTO，并于（Domain）EventSubscriber 使用技术底层注解GEventListener 进行事件监听

2.由（Domain）EventSubscriber 调用Domain）Applicationservice 进行订阅的实际业务编排处理

3.若你希望获取发布的消息的初始化数据，比如消息发布事件及其ID，你可以选择利用AuditApplicationEventxxxSubDTO>作为参数进行操作。

<!-- 来源：2024-11-01 083108#IMG_5988.JPG -->

）DDD事件驱动说明文档招聘4.0事件通信实现文档

程电心

更新于2024-09-0312:48浏览人数：18可读用户被引用

作者：眼、水牛

一.前言

本文档主要介绍目前招聘4.0中使用的事件驱动机制的实现方案。

下面附加两篇参考文档，一篇是招聘4.0事件通信的使用文档，一篇是SpringCloudStream的官方文档。

DDD事件驱动说明文档

Spring Cloud Stream官方文档

基本情况

招聘4.0使用的事件驱动机制是基于spring cloud stream框架进行深度定制改造而来。具体的使用方法可以查阅上面所列的参考文档。

下面阐述一下，招聘4.0针对业务情况进行定制化的点：

定制化@EventContentMapper支持将收到的事件转换成相应的接收DTO

定制化事件接收流程在消费事件前和消费事件后将事件进行持久化操作

·定制化消息路由中心统一收集事件并将收到的事件通过Spring的ApplicationEvent机制推送给感兴趣的消费者

·事件消费时进行租户隔离

一节将会针对上述所列的定制化功能阐述它们的实现方案。

三、定制化实现

本节将对上一节所列的定制化功能进行详细设计阐述。

统一消息路由中心函数是招聘4.0中所有消息的入口有且只有这个，具体代码位于

com.duovi.zhaopin.infrastructure.event.MessaaesubRouterconfiauration#consumer中。具体的使用方法是主要是通过应用配置文件的

<!-- 来源：2024-11-01 083114#IMG_5989.JPG -->

号40事件通信实现文档

#### 3.1 @EventContentMapper 的实现

@EventContentMapper 的主要功能是将统一消息路由中心从外部消息中间件（招聘4.0目前是RabbitMQ ）按照消息头的type 搭配@EventContentMapper 注册的反序列化类将消

息体的内容反序列化为合适的接收DTO类（具体就是打了@EventContentMapper的类）对象。

异构的订阅消息事件都会从这个路由中心进入。为了支持消息路由中心这个定制功能，统一消息路由中心函数在接收外部消息中间件的时候是以JsonNode进行接收的。上述的做

ApplicationEvent机制推送给感兴趣的订阅者。如果此时用Object对象或者其它Json序列化框架的低级类推送出去，那么势必造成消息风暴。无关的消费者也需要接收消息

并进行逻辑处理。

解都是用于启用eEventContentMapper的功能，区别前置只能设置一个@EventContentMapper注解的扫描路径，而后置可以设置多个包扫描路径。

eEventContentMapper 的实现其实十分简单，主要借助Spring的 ImportBeanDefinitionRegistrar扩展机制。在@EventContentMapper启动的时候，会将

EventContentMapperScannerRegistrar的registerBeanDefinitions 函数，在该函数中将 EventContentMapperScannerConfigurer 作为 BeanDefinition 注入到IoC 容器的postProcessBeanDefinitionRegistry 会被Spring回调，在这个方法里面会利用 ClassPathEventContentMapperScanner 对象扫描@EventContentMapperScan 配置的basePackage 路径下面所有打了@EventContentMapper 注解的类，并注册到 EventContentTypeRegistry 中去。其中键名为EventContentMapper#getValue（）的值，值为该类EventContentMapperScannerRegistrar

EventContentMapperScannerConfigurer

ClassPathEventContentMapperScanner

1利用mportDefinition机制lE人EventContentMapperScannerRegistrar

2回registerBeanDeinitions方法

3人IXEventContentMapperScannerConfigurer为类BeanDefinition

4mpostProcessBeanDefinitionRegistry方法

5扫描所有打@EventContentMapperScan注解的类并进行注册

EventContentMapperScannerRegistrar

EventContentMapperScannerConfigurer

ClassPathEventContentMapperScanne

图1注册扫描流程图

#### 3.2消息持久化的实现

招聘4.0的事件驱动机制会对接收到或者发送的事件进行持久化保存，可以实现消息补偿机制和消息日志审计的功能

持久化机制会在四个时机对事件进行持久保存，这四个时机分别是消息发送前（记录消息待发送）、消息发送后（记录消息已发送）、消息接收前（记录消息已接收待处理）

消息接收后（记录消息已处理完）。

注意：目前招聘4.0使用的消息持久化机制利用EvenDocORM对象的字段couroe来区分事件来源，同时也用来区分是接收到事件还是发送了事件。

<!-- 来源：2024-11-01 083120#IMG_5990.JPG -->

这种机制会导致一个事件的发送者和接收者不能是同一个服务，否则在持久化库中无法区分开来。

#### 3.2.1消息接收前和消息发送前的持久化

消息接收前和消息发送前的持久化逻辑比较简单，所以在本小节合并到一起描述一下。

消息接收前的持久化的主要逻辑是在统一消息路由函效接收到事件之后，在利用Spring的ApplicationEvent 推送给订阅者之前进行落库保存。

下面是节选自函数的关键代码

Object value - MAPPER.readValue(eventDTo.getData(),toString(),contentTypeRegistry.getTargetClass(eventDTo getType()ETYR

//持久化收到的消息

EventDT0Object> dto =EventDTOBuilder.fromSource(eventDTo).build(

dto.setData(value)

persistenceService.subscribeMessage(dto,null)

catch (MessagePersistenceException e)

持久化失败则不消费

LOGGER.error【MessageSubRouter 】事件持久化化异常e

return,

AuditApplicationEvent-Object event =new AuditApplicationEvent(thisvalue,eventDTo.getTenantId()

eventDTo.getId(）)

/通过Spring 自带的事件订阅机制将收到的事件转发出去

publisher.publishEvent(event

可以明显看到，在收到事件之后，先进行类型转换然后调用持久化服务进行消息持久化。最后，再将消息转发给订阅者。

消息发送前的持久化逻辑则是在发送方调用发送函数，将事件持久化之后在推送给实际的发送函数，让其将消息推送出消息中间件。下面是节选的关键代码

先持久化再发送

this.persistenceService.publishMessage(dto,null)

return MESSAGES_PoOL.offer(dto)

catch (MessagePersistenceException e

LOGGERerror（“消息持久化异常e）

throw new RuntimeException(e)

从代码中可以看出，函数先将消息持久化之后，再放到消息池中等待发送。

#### 3.2.2消息发送后持久化

发送后进行消息持久化是这个功能最难实现的地方。事件驱动机制使用的底层框架是Spring Cloud Stream，我们主要使用了它的函数式支持功能。将消息收发抽象成

Function 对象。其中，接收函数是consumer 类型的，而发送函数是 supplier 类型的。Spring Cloud Stream会在适当时候（具体来说是定时调用，默认是每秒一次）调用发送函数，将返回值推送进消息中间件。下面是摘抄自 Spring Cloud Stream 官方文档的一段话，大致意思是：不像Function和 consumer 它们由事件触发，Supplier 没有任何输入因此有不同的触发机制-Po1ler。Po11er拥有不可预知的多线程机制。由此可知，消息发送的 supplier是由Po11er进行异步定时调用。

an event (they have input data), Supplier does not have any inpu

<!-- 来源：2024-11-01 083126#IMG_5991.JPG -->

面是摘抄自Spring Cloud Stream 官方文档的一段话，大致意思是：“不像Function和consumer它们由事件触发，Supplier没有任何

输入因此有不同的触发机制--Poller。Po1ler拥有不可预知的多线程机制。”由此可知，消息发送的Supplier是由Po1ler进行异步定时调用。

As you have learned by now, unlike Function and Consumer, which are triggered by an event (they have input data), Supplier does not have any inpuan event (they have input data),Supplier does not have any inpu

而 Poller 由 PollerMetadata进行配置（具体可以查阅查刷SpringCloud Stream官方文档）。在 PollerMetadata有一个属性adviceChain 它提供了一系列用于 Poller 拉取和

发送消息前后的通知机制。

由于Po1ler的这个特性，它便成为了发送消息后就行持久化的突破点。我们可以尝试覆盖Po1lerMetadata并设置一个AfterReturning的增强通知。在这个增强通知上完成消

息发送后的持久化。

Bean(PollerMetadata.DEFAULT_POLLER

public PollerMetadata pollerMetadata(DefaultPollerProperties properties, MessagePersistenceService persistenceService

PollerMetadata pollerMetadata n properties.getPollerMetadata(

ArrayList<Advice>list =new ArrayLists>（

/下面这个advice将会在发送成功之后回调

AfterReturningAdvice advice -(returnValue, method,args,target

if(returnValue instanceof Message)

message (Message-?)returnValue

MessageHeaders headers = message getHeaders（)

if(headers.containsKey(uid")&&Optional.ofNullable(headers get（uid)isPresent

7/如果消息头中存在uid，那么更新事件审计为已发送，增加reuireNonNu11抑制告警

String uid = Objects.requireNonNu1l(headers get（uid")).toString()

persistenceService completePublishMessage(uid null)

list.add(advice

pollerMetadata.setAdviceChain(list)

return pollerMetadata

上面的代码示例向 IoC容器里提供了一个新的Po1lerMetadataBean，并指定为Bean的名称为PollerMetadata.DEFAULT_PoLLER。在代码的第6-16行，声明了一个

AfterReturning类型的增强通知，在poller的方法调用完成之后进行发送成功消息持久化。第17-19将通知设置到PollerMetadata Bean的adviceChain属性中去。

#### 3.2.3消息处理完成后持久化

这部分跟事件消费时进行租户隔离的实现机制密切相关。故放到后面一起介绍。你可以点击超链接跳转。

#### 3.3搭配Application Event实现应用内的转发

使用spring的Application Event机制将事件在应用内进行二次转发这个功能是在统一消息路由中心函数和@EventContentMapper这两个的基础上实现的。

<!-- 来源：2024-11-01 083133#IMG_5992.JPG -->

EventDTO-JsonNode>s consume

eturn eventDTO

LOGGERtrace（【MessageSubRouter】接收到事件数据：）

eventDTO

(contentTypeRegistry.isRegister (eventDTo getType

人消息发布

try

Object value = MAPPER.readValue(eventDTO.getData().toString

contentTypeRegistry.getTargetClass(eventDTO getType(

7/持久化收到的消息

EventDTO-Object> dto =EventDToBuilder.fromSource(eventDTO)

persistenceService subscribeMessage(dto null)

catch (MessagePersistenceException e)

7/持久化失败则不消费

LOGGER.error

【MessageSubRouter】事件持久化化异常，e

return:

AuditApplicationEventObjectevent -new AuditApplicationEvent-(thisvalueeventDTo getTenantId().eventDTO.getId（)7/通过Spring自带的事件订阅机制将收到的事件转发出去

publisher.publishEvent(event)

catch(IoException e)

LOGGER.error（【MessageSubRouter】转换事件数据异常：

e getMessage

return

LOGGER.trace（【MessageSubRouter】接收到内容无法识别的事件：

eventDTO.getData

上述代码的第5-7行在收到事件消息之后，通过@EventContentMapper机制将接收的JSON对象转换为正确的接收DTO。在第19行利用ApplicationEvent机制广播给应用内的监听者。如此便实现了利用ApplicationEvent进行应用内转发。

#### 3.4事件消费租户隔离

由于招聘4.0是一个多租户Saas系统。事件消费理应进行多租户处理，否则会导致消息消费时租户之间的数据数据隔离被打破的情况。

招聘4.0的不同租户的流量是通过HTTP的Header进行区分的，但是一旦通过异步事件进行事件发布此时便会丢失租户标识。

为了解决上面这个问题，必须在进行事件处理是恢复出原来的租户上下文。为了达到上面的目的，需要分两步走。

首先，将租户id作为消息体的一个字段。保障在消息传播过程中不丢失租户信息。

其次，在进行事件处理时用消息中保存的租户id重新恢复租户上下文。

这里面最困难的地方是实现最后一点。由上面的介绍可知，事件处理是在ApplicationEvent的监听者中进行的。那么就必须在监听器被回调前进行租户上下文设置，在回调之

后清理租户上下文。

为了实现上面的设想就必须对Application Event的消息推送机制进行定制化。为此比我设计了AuditSimpleApplicationEventMulticaster类，它会在回调监听器的时刻设置租

<!-- 来源：2024-11-01 083139#IMG_5993.JPG -->

event instanceof AuditA

ResolvableType eventType

type-e

Executor executo

ament

super getTaskExecuto

Assert.notNull(executor

askExecutor

executor

线程池不能为空

collection<ApplicationListener

listeners = getAppl1

Listeners = get

long count -listeners.stream（).filter(it

listeners stream(

Assert.state(count

同一时间的监听器多于一个

for(ApplicationListener? listener

listeners

(1istener instanceof AuditApplicationListenerMethodA

(listener instanceof AuditApplicatio

TenantContext.set(((AuditApplicationEvent

invokeListener(listener

event

finally

TenantContext.remove

else

if(super.getTaskExecutor（)=null)

executor.execute

invokeListener(listener,event

else

invokeListener(listener event)

else if (event instanceof MongoMappingEvent)

ResolvableType type - eventType = null 7 eventType

getDefaultEventType(event)

for (ApplicationListener?listener

getApplicationListeners(event,type)

invokeListener(listener, event)

else

super.multicastEvent(event,eventType

上述代码中，先判断事件是否为AuditApplicationEvent（统一消息路由中心函数通过Application Event转发的事件正是此类型）。如果是则在调用监听器的回调函数时，前后代码增加设置和清理租户上下文的代码，具体位于13-18行代码。

眼尖的你，可能发现了有一个判断监听器是否为AuditApplicationListenerMethodAdapter类型的判断语句。这个AuditApplicationListenerMethodAdapter类由什么作用其实，这个跟上面还没说明的消息处理完成后持久化机制有关。这个AuditApplicationListenerMethodAdapter在监听器回调函数被调用之后会自动将消费成功的事件落库。具override

public void processEvent(@NonNull ApplicationEvent event)

(event instanceof AuditApplicationEvent)

Object[] args =Optional.ofNullable(resolveArguments(event)

String eventId=(（AuditApplicationEvents7-)event)getEventId

Object result = doInvoke(args)

if（result != null）

<!-- 来源：2024-11-01 083146#IMG_5994.JPG -->

DDD

技术工程中心信息平台组

DDD事件驱动说明文档>招聘4.0事件通信实现文档

else

try

//更新事件为消费成功

getPersistenceService().completeSubscribeMessage(eventId,null

catch (MessagePersistenceException e)

logger.error（"审计事件持久化异常：

logger.trace(No result object given  no result to handle

18

else

super processEvent(event)

protected void handleResult(@NonNull Object result String eventId)

if(REACTIVE_STREAMS_PRESENT && new ReactiveResultHandler().subscribeToPublisher(resulteventId))if（logger.isTraceEnabled（))

logger trace(Adapted to reactive result: +result)

+result)

26

else if (result instanceof CompletionStage)

(CompletionStage-P-) result) whenComplete(（event,ex)

if（ex!-nu1l

handleAsyncError(ex)

else if (event I-nu11)

publishEvent(event)

completeSubscribeMessage(eventId)

else if (result instanceof ListenableFuture)

(ListenableFuture7-) result).addCallback(

/SuccessCallback-0b1ect

1f（o!=null）有

publishEvents(o.eventId)

this::handleAsyncError)

else

publishEvents(result,eventId)

上述代码可以发现，我们会在两个地方调用事件持久化。第一处是代码中的第12行，第二处是代码中的第33行。

四、框架实现

#### 4.1事件发送

在调用工具MessagePublisher#doPublish方法之后，PollingConsumer会定时获取内存中的消息进行事件分发

<!-- 来源：2024-11-01 083154#IMG_5995.JPG -->

四、框架实现

#### 4.1事件发送

在调用工具MessagePublisher#doPublish方法之后，PollingConsumer会定时获取内存中的消息进行事件分发spring integration精果

MessagePublisher

消息池

PollingConsumer

AmqpOutboundEndpoint

事件发送栏载

RabbitTemplate

事件DB

持久化事件

完成持久化

新增事件

完成发布

定时获取消息

最新消息

创建rabbitTemplate.发送消息

创健与rabbitMQ连接，并发送消息

修改消息状态

完成持久化

成发送

事件DB

消息池

AmqpOutboundEndpoint

事件发送拦截器

MessagePublisher

PollingConsumer

RabbitTemplate

#### 4.2事件订阅

在上述的@EventContentMapper中实现订阅指定的MQ队列，从而实现MQ 消息订阅

此处主要说明如何实现消息分发

springintegration格e

spring事件

招聘4.0注册事件监听器

MQ 消费者

MessageProducerSupport

AmqpInboundChannelAdapter

<!-- 来源：2024-11-01 083202#IMG_5996.JPG -->

DDD事件驱动说明文档

动说明胶档

#### 4.2事件订阅

在上述的@EventContentMapper中实现订阅指定的MQ队列，从而实现MQ 消息订阅

此处主要说明如何实现消息分发

springintegration框

AmqpInboundChannelAdapter

MessageProducerSupport

招聘4.0注册事件监听器

spring事件

KTDB

监听队列事件

返回消息

在适配器中找到进行监听消费

适配器便用事件生

修改事件状态，持久化事件

完成持久化

发送自定义spnng事件，根据监听者进行事件分发

完成消费

ack

MQ消费者

AmqpInboundChannelAdapter

事件DB

MessageProducerSupport

招聘4.0注册事件监听器

spring事件

死信队列

如若在消费springcloundstream事件异常之后，

默认会通过配置是否启用，从而针对异常情况默认将消息投放至死信交换机中

spring.cloud.stream.bindings.consumer-in-0.consumer.autoBindDlq-true4.3rabbitMQ

现有的rabbitMQ采用集群部署方式，具体参考：

http://oa.doc/kms/000hOe

#### 4.4延迟队列
