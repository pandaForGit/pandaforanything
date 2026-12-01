# Flowable 核心原理与机制解析（工作流文档续）

> 流程启动、命令执行器、拦截器链、节点流转 Agenda/Operation

> 来源照片：2024-11-03 163154 ~ 2024-11-03 163210（共 3 张）· 由 OCR 结果整理，已按规则纠错并去除界面元素

---

<!-- 来源：2024-11-03 163154#IMG_6052.JPG -->

技术工程中心信息平台组

技术文档

上图所示为流程启动关键节点图，主要由以下几部分组成：

### 1.启动命令封装（橙色部分）

核心工作：通过将bpmnXML格式文件解析为程序可执行的内存对象：Process。

获取流程定义ProcessDefinition（通过入参<流程keyor流程id>找到对应的流程定义ProcessDefinition）

加载解析.bpmn20.xml文件（工作流原始文件-符合bpmn2.0规范）

·生成bpmnModel（工作流的JSON数据格式描述）

·生成Process（工作流的可执行内存对象）

### 2.命令执行器（蓝色部分）

主要功能：流程执行过程中会添加各种拦截器，其中最为核心的是CommandInvoker

·LogInterceptor：当日志级别为debug时，会输出启动日志

·SpringTransactionInterceptor：Spring事务管理，用户事务的doTransaction、commit、rollback

CommandContextInterceptor：执行SqlSession close方法，将数据进行持久化

TransactionContextInterceptor：事务上下文

BpmnOverrideContextInterceptor：清除缓存当中的数据

CommandInvokerInterceptor：真I正执行启动流程命令的拦截器

### 3.节点流转（绿色部分）

主要功能：完成对流程节点的执行，及找到下一个可执行节点，直至流程运行完成。

其最核心在于DefaultFlowableEngineAgenda，该类声明并持有operations，每个节点操作会被封装成Operation，进行节点的流转（命令模式，只关心执行，不关心执行了什operation 出队

CommandInvokerinterceptor

执行 operation.run ()

初始化流程起始节点

startCmd.execute0

type

构建

ContinueProcessOperation

.executeOperations0

poll

Operation Queue

执行队列中操作

Add TakeOut Operation

<!-- 来源：2024-11-03 163204#IMG_6053.JPG -->

技术工程中心信息平台组·）技术文档>

告普聚合监控

CommandInvokerinterceptor初始化流程起始节点

执行 operation.run0

startCmd.execute0

type

ContinueProcessOperationexecuteOperations0

执行队列中操作

Operation Queue

Add TakeOut Operation

executel

记录节点开始

执行

节点/边界

Continue

判断

ProcessOperation

Add Continue

续流转操作入队

是否结束节点？

执行蓝听器

Add End

结束操作入队

后置顺序流可执

有后置顺序

记录节点结束

获取默认分支

行生合list

流？

计算结果（true）

TackeOutgoing

节点/边界

Multi Add Continue

SequenceFlow

判断

多个继续流转操作入队

Operation

遍历 list 设置执行节点为顺序流

设置

Add Continue

记录节点执行结束

ContinueOperation

继续流转操作入队

运行态RU相关数据

EndExecution

（包含本地变量

子流程相关流程删除

Operation

ask以及节点等

<!-- 来源：2024-11-03 163210#IMG_6054.JPG -->

重点：上图为节点流转图，节点流转的核心是AbstractAgenda，其默认的实现是DefaultFlowableEngineAgenda。

该类持有变量operations，operations是个一个堆栈，在节点流转过程中，通过DefaultFlowableEngineAgenda一系列操作可以将不同的操作压入栈中，然后运转过程中，将每个操作弹出栈进行命令的执行。

这里的operation指默认实现了AbstractOperation的操作类，AbstractOperation的实现类如

选择AbstractOperation的子类（已找到10个类）

ContinueMultiInstanceOperation (org.flowable.engine.impl.agenda)

ContinueProcessOperation (org.fLowable.engine.impl.agenda)

fLowable-engine

DebugContinueProcessOperation (org.flowable.engine.impl.agenda)

flowable-engine

DestroyScopeOperation (org.flowable.engine.impl.agenda)

flowable-engine

EndExecutionOperation (org.flowable.engine.impl.agenda)

fLowable-engine

EvaluateConditionalEventsOperation (org.fLowable.engine.impl.agenda)

fLowable-engine

ExecuteInactiveBehaviorsOperation (org.flowable.engine.impl.agenda)

fLowable-engine

Flowable-engine

fLowable-engine

TakeOutgoingSequenceFlowsOperation (org.flowable.engine.impl.agenda)

fLowable-engine

TriggerExecutionOperation (org.flowable.engine.impl.agenda)

flowable-engine

例：继续流转压入ContinueProcessOperation，结束流程压入EndExecutionOperation。

### 4.领域驱动设计&微服务&工作流

#### 4.1.名词解释

微服务是模块化的一种架构风格，可规避单体应用业务耦合度高、系统难以进行横向扩展、框架易腐蚀的问题，但是微服务该如何划分才合理是个问题，划分过大容易重蹈

单体应用的覆辙，划分过小会导致维护成本过大。

·领域驱动是一套方法论，可以指导微服务系统架构的进行业务划分，提出业务边界、对象、上下文、事件等概念，可以让开发团队对业务有更清晰的边界认识，进而将具体

的业务划分到合适的领域中

基于上述两者间的关系，我们考虑基于DDD（领域驱动设计）指导的微服务架构去进行招聘系统的重构工作。

#### 4.2.设计方案

工作流所涉及的业务实体包含：流程模板、流程节点、流程实例、流程任务、流程历史。这些实体的相关性很高，功能耦合较紧，按照DDD的思想，可以理解并划分为一个聚

合。

撇开参数管理、系统管理等通用功能，流程完全没有必要再拆分出来被其他组件单独消费，因此基于微服务高内聚的原则，在招聘4.0系统中，我们将工作流作为一个单独的领域

（流程域）进行开发。
