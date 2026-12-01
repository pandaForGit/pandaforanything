# 关于 DDD（领域驱动设计）的复盘整理

> 复盘文档 · 招聘系统重构落地 DDD 的两年历程、阶段成效与反思

> 来源照片：2024-11-01 082935 ~ 2024-11-01 083252（共 23 张）· 由 OCR 结果整理，已按规则纠错并去除界面元素

---

<!-- 来源：2024-11-01 082935#IMG_5976.JPG -->

知识园地

问题排查记录/复盘文档关于DDD（领域驱动设计）的复盘整理

技术工程中心信息平台组

关于DDD（领域驱动设计）的复盘整理

秋仔创建于2023-12-0414:50浏览人数：57可读用户点赞数：6打赏人数4

1前言

自招聘重构工作推进以来，大概花费至今将近2年的时间；起初定义“DDD指导微服务落成”的理念一直贯彻在后端的开发工作中，但是没有较客观地去总结过这一套开发模式究竟效果如何，收益怎么样。笔者也遇到过类似“DDD到底好不好用”、“DDD在实际开发中究竟在哪方面起到了成效”等等提问，本文希望可以做一个复盘整理，去聊一聊DDD落实至今的一些历程和总结。

本文不再针对“DDD是什么”、“微服务是什么”这类概念问题做过赘述，有兴趣可以自行了解。

历程这个篇幅主要记录了从开始至今的发展迭代，内容更多是笔者的个人角度出发，存在主观看法，不一定完全正确。

#### 2.1阶段一：模仿，摸索

在团队内部，微服务是新的，DDD是新的，既然DDD可以指导微服务的划分落成，那就预研、模仿，引入DDD的概念，推进落实。

看了网上一大堆关于DDD的资料，从中也筛选了一些比较有参考价值的，但是总体来说还是很”虚。大部分资料提到的都是概念，告诉你“什么是什么”，很少会直接告诉你什么怎么用：它不像微服务的技术架构那样可以“摸得着，比如说”xx场景可以有xxx技术选型，具体怎么用

但是看了一圈资料，大差不差，战略设计”+“战术设计”都是较明确的。

战略设计：通过事件风暴，对业务进行领域建模，对齐团队认知。

领域建模不一定需要“事件风暴”，但是大多数资料提到的都是用这个方式，我们也尝试着去模仿。

战术设计：根据领域模型，落实DDD风格的代码实现。

对于大多数程序技术人员而言，具象的东西才更好理解，比如：你不用跟我扯概念，你给我个代码例子告诉我怎么写代码，我安着这个代码风格模仿着写就好了2.1.1战略设计

<!-- 来源：2024-11-01 082942#IMG_5977.JPG -->

#### 2.1.1战略设计

针对招聘系统的业务，我们初步划分了各个领域，印象中也通过线下开会对齐过多次，领域的职责也是较明确的。

回想起来，至今还觉得比较有意思的一个设计点：原招聘系统在候选人投递简历进中之后即可在后台管理站中管理简历，但是当时过于痴迷很多领域概念设计，提出投递之

后的产物应该是投递单，而不是简历，这一概念设计进一步经过线下会议的讨论发散之后，对应解决了投递站进行投递管理站管理简历“的产物解耦问题，这一个领域建

点管理简历“的产物解精问题，这一个领域建

模对应填充了投递领域的投递行为，目前也延续着这套设计，且当前而言看起来是一个正确的想法。

当然，类似的想法还有其他点子，比如说，补资料这个业务，我倾向于产物是一个补资料单“，有点类似补工的作用，这样能既能依次记录行为产物，也不污染初始的投

补工的作用，这样能既能依次记录行为产物，也不污染初始的投

递内容。

个人感受在这一环节，团队内部可以对齐对业务的理解，针对问题去想一些功能设计上面的点子也能够得以被采纳，对于程序开发而言，能做到设计能力方面的提升，不仅

仅只是个crudboy”.

对于如何划分各个领域，对我影响较深的一个观点：“断电，用纸和笔思考T系统的工作逻辑（可详见具体出处：

https:/insights.thoughtworks.cn/ddd-business-design/).

个人理解：在我们进行业务设计、领域划分时，脱离了IT系统的、传统线下化的事物即是我们需要关注到的业务设计。

基于这个观点的影响，我的思路变成了“断电后，线下化招聘工作是怎么进行的？”，从而对招聘系统业务认知即为：

招聘系统，说白了，就是“招人”的系统，能够让求职者在这个系统上面进行登记，让企业评判求职者是否符合需求，让求职者最终变成企业员工，这一套流程就是招聘系统最核心的价值输出，基于此，定义了三个核心业务线，即核心域/体系：投递领域/体系、笔面试领域/体系、入职领域/体系，由这三个核心城引领着招聘系统去输出其最核心的价值。（详细可见：DDD指导招聘4.0业务落地实践）2.1.1.1关于事件风暴落实

在初步划分了各大领域后，需要针对领域进行事件风暴，最终输出领域模型

事件风暴采取的是线下会议的方式，针对业务，在会议室的玻璃墙上，用笔划分，进行建模讨论。团队内部起初采用的是“XX已xx”这种过去完成式的表达，罗列出来一个个业务事件，最终去探索业务模型，包括聚合根是什么等等。

有几次事件风是确实很别扭，针对一些业务没有深入挖掘，亦或是业务实在是简单没办法深入挖掘，有时一次事件风景讨论下来，事件基本围绕“×已新增”、“x已更新”

xx已禁用”、x已删除”诸如比类，有点像是增删改查业务的复刻

当时也有简单总结了下，有些业务没到业务闭环的时候确实仅存在增删改查的操作，有些业务在当前阶段并没必要深入去进行挖掘。本来也怀疑，花时间、花成本去做线下

的事件风暴会议是否真的只是开一次会，为了做而做？但是回想起来，其价值确实真实存在

举个例子，一个模板的禁用业务，禁用的定义是什么？禁用之后会发生什么？禁用之后，正在使用模板的业务如何处理？模板的升级会不会受到禁用的影响？诸如此类一系

列定义，在事件风景阶段均可以在内部实现统一的对齐。

#### 2.1.2战术设计

DDD引入了很多概念，领域、子域、边界上下文、聚合、聚合根、实体、值对象等等。如何基于对这些概念的初步理解去实际结合到程序的代码开发工作中，这个问题是当下必这些概念如果仅仅停留在概念阶段，对于实际的程序开发工作没有起到工正向的作用，只盘给开发工作带来成本和阻碍。因为很现实的一个问题是：开发程序大多数都是接触

固有的一套三层框架进行开发，短时间内必然是很难进行开发思路的转变。

所幸，针对这一块的资料，外界说法都是比较统一的，代码结构的分层还是明确的，基本都是围绕”接口层”、“应用层”、“领域层”、“基础层这四个分层去拆分，依赖关系、职责也比较清晰。基于此，边探索边拿一个实际的业务进行代码案例编写，最终输出初版的代码案例。

<!-- 来源：2024-11-01 082949#IMG_5978.JPG -->

#### 2.2阶段二：迷，怀疑

#### 2.2.1关于事件风暴&领域建模的落实

项目开发进度明显延期，业务开发成本明显增加。对于开发流程而言，加入“事件风暴会议、领域建模设计”这些环节后，整个开发环节陷入严重滞后的情况，线下会议、模型来回对齐等等，这些都需要花费时间、人工成本。

外界因素还会关注到与旧系统的对比，如性能，业务功能Bu8，需求响应效率等等，没有预想中的改善效果，甚至重构系统的表现更差劲。

所提倡的降本增效，在重构工作中完全得不到体现。

在项目迭代过程中，存在正常的业务变动，涉及调整领域建模，进行重新对齐，且调整对齐领域模型的成本不亚于领域建模初始化。成本的一度投入，不经怀疑领域驱动设计这一阶段思考更多的是如何从哪些环节进行效率提升，也对应采取了一些小措施，例如，由程序主导先行对已有策划案进行领域建模再在线下会议对齐，减少线下扩散讨论程序团队想要更完整的业务方案去进行事件风暴建模，但是策划团队的思路是目前优先考虑给一些较粗略的策划案，推进现有业务的开发，然后再进行多次迭代完善补充。团队内部，策划想从这个角度也可以验证这套开发模式在需求响应速度这一方面的表现如何，业务提需求给到开发团队到实际响应能否较旧系统有更好的表现；程序想有基于更完整的业务场景进行领域建模，尽量提高当前模型的可用性，尽量减低后续改动的成本。

领域驱动设计主张“统一语言”，其目的在于：团队内部（包括各职能）对业务的认知达到强一致性对齐：其主要作用在于：项目迭代过程中，降低由于主观因素的影响造成架构腐化（包括业务架构、技术架构）风险。但是实际价值没有办法量化，陷入迟疑。

所调统一语言，是否有存在的必要？针对于策划室的业务对齐，转换成领域建模的对济，其实并没有办法在建模图得到完整的业务呈现。

你说不希望程序与策划团队之间沟通对齐的都是技术语言（比如说数据库怎么设计，哪里哪里加个字段），这会增加双方沟通的成本，而且不科学。但实际引入DDD后，学习成本依旧存在，只不过是转移到了DDD模式而已

代码框架初步定了，或存在过度设计的地方，制定的一些代码开发规范可能成为开发工作的负担，如过于关注代码层级之间的防腐设计，多层之间的调用传参等都是由较多的POJO类承载，目DTO的定义也很多样化等等。

程序人员对于POJO的定义进行了反馈，但实际对于开发效率有多大的是响，并没有一个量化的指标，从代码量看确实是一个沉重的负担，代码防高设计VS开发维护成本之间的权衡这点在当时冷有引起较大的关注

<!-- 来源：2024-11-01 082955#IMG_5979.JPG -->

有多大的影响，并没有

的权衡，这点在当时没有引起较大的关注

量化的指标，从代码量看确工是

的米注

代码防席设计Vs开发维护成本之间

DDD代码分层在开发工作的落实过程中，会因为没对齐规范认知出现违反规范的情况。每个程序开发人员会对DDD的分层有自己的理解，一些小的细节没有得到把控时，更多地达到的业务内聚于领域服务中”的想法是相违背的。

尝试过将问题放到线下会议进行程序之间的讨论对齐，但是认为都是在探索阶段，且问题并没有优先到需要及时得到解决的地步，所以充许多方面发散，进行小范围的尝试，根据具体的效果再进一步确认方案。

#### 2.3阶段三：挖掘，坚持

#### 2.3.1强调“业务内聚”后，所带来的正向反馈

我们试图从DDD开发模式中去收获预期的一些成果反馈，奈何在项目重构前期的过程中没有遇到过预期的一些问题场景。随着项目的不断迭代，我们逐步发现挖掘了部分业务的调整已经逐步往我们预期的方向进行靠拢。

在一次业务调整中，我们发现原先的领域模型已经存在领域划分不合理问题，并结合当下的开发团队情况计划做一次领域调整。当时预期目标是将一块领域业务迁移到另外一块领域业务中，如果从技术的角度出发，即是将一块业务从A服务迁移到B服务中。这种场景下，我们预期只要“领域业务”足够内聚，便可只关注一些技术实现的点（如对外提供的接口、数据迁移、仓储的实现转换），可以完全不用梳理业务逻辑。不出意外，此次迁移涉及到的业务算是比较内聚目简单，工作重点如我们所愿确实只需要关注到技术实现，针对业务代码则完全是复制粘贴过来即可。

面向对象的编程思想，在此次调整过程中，明显感受到了对业务所带来的好处。

我们仅需要关注到数据持久化处理+对外提供的服务接口进行调整，甚至数据持久化技术从MySQL调整为MongoDB都不会影响业务逻辑（当然，前提是数据转换层得处理正当然，在一些更多关注于数据查询的业务进行技术底层调整，工作重点就变成了数据转换层的处理了。例如，我们为了统一MySQL的ORM技术，调整了Spring-Data-JPA为Mybatis-Plus，虽然说业务逻辑是无需改动的，但是服务涉及到对外提供查询的范围是比较大的，所以需要关注在数据转换这一块处理。

还有，我们发现业务如果不内聚在领域层的话，也是需要额外去了解到业务逻辑的，这正是侧面反映了我们的领域服务内聚有时是没有做好的。比如说，我们把本该归属于业务的一些判断放在了实现方法上，最终导致程序需要去了解底层实现逻辑是否存在业务判断，这是错误的。

最终，我们确定在业务复杂度更高的场景，DDD这套面向对象的开发方式如若能的够运用得好，业务逻辑体现在上层逻辑，提高团队的关注度，封装底层实现，这将给开发团队带来更长远的收益，在很大程度可以避免传统业务开发中常见的业务逻辑代码分散的问题

#### 2.3.2开发团队对于业务设计的进一步对齐手段

传统的开发模式常规是在“策划案评审”、“技术方案评审“阶段去对齐业务，但是我们把DDD的概念以及跟领域体系相关的一些内容进行推进落实，目的是想在不同职能间对业务

<!-- 来源：2024-11-01 083003#IMG_5980.JPG -->

3复盘总结

#### 3.1目标、方向存在迷失

任何引入新的技术以及架构，目的都是为了解决业务开发中碰到的问题。

DDD的引1入，在初期是比较明确职责重心是“指导微服务划分”，对其的利弊也进行了初步的评估。

但是在推进落实中期，能明显感觉到其所带来的正向反馈不是立竿见影的，阶段性的成效以及成果也没有想力法进行量化输出。这会导致在落实的过程中，影响团队推进的决心，方向是存在迷失的。这一点也在初期评估范围内，但是没有预料到影响周期是超出预估的。

### 1.明确对齐新模式解决的问题，明确目标

### 2.定好目标并进行阶段性复盘，量化成果产物

#### 3.2过于注重业务架构，忽略了技术架构

面向对象编程思想体现在DDD开发模式的方方面面，期间过于注重业务架构的设计，忽略了技术底层的把控，导致在推进过程中需要去填补一些技术债。如上文提到的例子，由于没有过多关注于ORM框架选型，即仓储层抽象化，未关注到仓储层的实现，导致最终存在多种ORM技术集成。这无凝是给开发工作带来负担的，最终需要花费成本去做调整。

这类问题在传统的开发模式下是比较容易进行暴露的，在DDD模式下采取极端的方式对待其实是反其道而行之的，也是属于经验积累的一部分。

反思改进：在关注业务架构的同时，技术架构不能丢。架构在演进过程中，不应该采取极端的处理方式。还有团队的实际情况，结合看待，相辅相成才是最合适的方式。3.3面向对象与面向数据库编程的对比

常见开发模式更多关注于数据库表的设计，在技术方案阶段于程序团队内部进行对齐；DDD开发模式关注在领域对象的设计，在建模阶段于整个开发团队内部进行对齐。明显的不同点在于，在DDD的开发模式中，程序的方案不仅限于关注在数据库E-R图、流程图的设计，针对业务也能能通过领域对象设计与其他职能进行对齐。但是，并不是所有的业务都有必要拉长方案设计周期去做好业务对齐工作，包括在同一个项目系统架构下，我们也可以融入集成传统开发模式去适配业务。例如，招聘系统的文件业务领域定位即为支持域业务，不会存在过多的复杂业务逻辑，仅关注对外支持提供服务即可，所以我们对这块业务的设计即回归到传统开发模式，降低开发成本（当然，如果你的业务核心就是文件相关，那就应该是另外一种处理方式了）。

总结：对于复杂业务的关注点更多应该回归到业务本身，做好数据库设计仅是对技术的要求，但是如若以此为核心采取面向数据库编程的方式并不足够，可以引入其他模式进行补充。来回对齐、反复推敲的产物，或才是能经得起时间的考验。

#### 4.1不是微服务，能不能引1入领域驱动设计

<!-- 来源：2024-11-01 083009#IMG_5981.JPG -->

DDD

信息平台组

问题查记录/复盘文档）关于DDD（领域驱动设计）的复盘整理

行补充。来回对齐、反复推敲的产物，或才是能经得起时间的考验。

#### 4.1不是微服务，能不能引1入领域驱动设计

目的是协助业务进行划分（非微服务架构的项目也能做到模块化的业务划分），但是不一定需要把所有的概念都进行集成引「人（如领域模型设计等），如果需要不妨选择性进4.2DDD有用吗？用法有标准吗？什么时候可以用上？

·有用。建议明确目的，进行目标拆分，再进行阶段性的验收，虽然这件事听起来具备一定难度，但是有可行性的。

·没有标准。DDD更多是一种设计思想，各种具象的方式以结合自身业务团队进行考虑引入。

·结合自身项目业务以及开发团队进行考虑，问题场景可以但不限于以下：

。采用模块化的开发方式，但是对模块化的划分不存在方法论指导。

。业务专业性较强，团队内部对于业务存在较大的沟通成本。

。业务复杂度较高，体量较庞大，提前预防后续业务架构、技术架构的腐化。

重要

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

<!-- 来源：2024-11-01 083245#IMG_5997.JPG -->

DDD学习路线

DDD学习路线

秋仔更新于2022-10-1209:22浏览人数：26可读用户

22岗1

写在前面

领域驱动设计（DomainDriverDesign，DDD）是指导微服务划分的一种设计思想，最核心的概念在于“领域“二字

①首先，需要明确的是：DDD的重心是思想，而不是代码层次划分等其他内容，所有关于DDD的层级划分、框架分层设计都只是协助我们理解这套思想的工具、方式（换句话说，它的出现，目的不是为了直接教你怎么写代码，而是教你如何把领域业务以更合适的方式去用代码体现），

②其次，围绕“思想”重心，可分为三个阶段进行学习：

### 1.基础概念理解

目的：理解什么是DDD，掌握相关的概念（如领域、限界上下文等），将研发团队与业务团队对DDD的认知同步在一个水平面

方式：带着下文罗列的问题，阅读DDD实战课

推荐：研发团队、业务团队

### 2.战术设计

目的：理解在DDD思想指导下的代码应该如何落实，保证研发团队内部附代码编写的统一认知

方式：带着下文罗列的问题，阅读阿里技术专家详解DDD

推荐：研发团队

### 3.持续学习

目的：持续优化团队开发模式，深入理解DDD思想，反复推敲、迭代找到适台自己团队的开发模式

方式：推荐阅读关于DDD领域驱动设计的理论知识收集汇总

推荐：研发团队

③最后，DDD目前还在持续探索阶段，有些设计与落实并没有绝对的对错之分，只要不跳脱于这套设计理念的，其实都是在可接受范围内。我们的目的也不是为了DDD而DDD，只是学习其最有价值的一些观念，去贯彻落实到我们平时的业务研发工作中，协助项目更好地迭代推进。

DDD实战课

01|领域驱动设计：微服务设计为什么要选择DDD？

### 1.什么是战略设计？需要做什么？

### 2.什么是战术设计？需要做什么？

### 3.领域专家一般是什么人？

子域核心城通用城和支塔城：俱值公不清2

021领域

<!-- 来源：2024-11-01 083252#IMG_5998.JPG -->

DDD学习路线

021领域、子域、核心域、通用域和支撑域：傻傻分不清？

### 1.你认为，领域最重要的概念是什么？

### 2.如何描述领域与子域的关系？

3.将一颗桃树作为研究领域，则其根、茎、叶、花、果实和种子等器官则是细分后的问题子域，这个说法对吗？

4.在保险领域中，我们可以根据业务关联度以及流程边界将保险领域细分为：承保、收付、再保以及理赔等子域，而承保子域还可以继续细分为投保、保全（寿险）、批改（财险）等子子域。这个划分是否合理？

### 5.核心域、通用域、支撑域的概念是什么？

6.尝试给招聘业务做一个领域拆分，在你看来，哪些子域是核心域，哪些子域是通用域和支撑域？

031限界上下文：定义领域边界的利器

### 1.什么是限界？什么是上下文？合在一起怎么理解？

041实体和值对象：从领域模型的基础单元看系统设计

### 1.实体和值对象的主要区别是什么？

### 2.怎么理解“领域建模优先于数据建模”？

051聚合和聚合根：怎样设计聚合？

待后续补充

061领域事件：解耦微服务的关键？

1.你认为“领域事件”机制的地位是什么？换句话说，什么时候应该用“领域事件”驱动？

07|DDD分层架构：有效降低层与层之间的依赖

待后续补充

081微服务架构模型：几种常见模型的对比和分析

待后续补充
