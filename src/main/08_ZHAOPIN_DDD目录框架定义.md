# ZHAOPIN DDD 目录框架定义

> 版本记录、依赖倒置层（di）、dto 归属、CQRS Query、outside/OutService

> 来源照片：2024-11-01 083436 ~ 2024-11-01 083459（共 5 张）· 由 OCR 结果整理，已按规则纠错并去除界面元素

---

<!-- 来源：2024-11-01 083436#IMG_6010.JPG -->

2、ZHAOPIN DDD 目录框架定义

备注

2021.08.26

1）增加di层，抽取基础层的依赖倒置职责；2）dto定义移至application层；3）引入事件驱动相关定义；4）引入CQRS的Query相关定义，解2021.09.30

决常用场景的查询复杂问题

2023.12.261）增加outside 以及OutService定义，解决业务内聚于domain层而又只能往application层去写代码的问题《DDD领域驱动设计一一分层架构和代码模型》，外网：同https:/blog.csdn.net/w1lgy/article/details/111566243《DDD领域驱动设计实战一一分层架构及代码目录结构》，外网：

查动

https:/bbs.huaweicloud.com/blogs/detail/273978

基于上述的目录框架为基础，进行优化调整，目的是调整为项目组内适用的、更合理的目录层级。

基础层

用户接口层

用户接口层

应用层

应用层

领域层

领域层

基础层

<!-- 来源：2024-11-01 083442#IMG_6011.JPG -->

DDD

计文档DDD代码结构模型

1.interfaces、application、domain和 infrastructure 四个目录保持不变，职责功能亦保持不变2.基于上图进行依赖倒置改进，将基础层进行优化改进。新增di（依赖倒置）层分担infrastructure的职责

用户接口层

应用层

依赖倒置层

领域层

基础层

3.对四个目录内的子级目录进行微调变动，如将dto放置application层等

用户接口层（interfaces）代码模型

用户接口层代码模型目录包括：restful、message

 interfaces

message

restful

restful:restful http 接口

message：消息通信路由入口

应用层（application）代码模型

用户接口层代码模型目录包括event、service、assembler、dto。

B application

bllassembler

levent

bil query

a service

<!-- 来源：2024-11-01 083447#IMG_6012.JPG -->

动设计）文档

DDD代码结构模型

ml event

equery

service

assembler：实现DTO与领域对象之间的相互转换和数据交换。理论上Assembler总是与DTO一同被使用。

·dto：数据传输的载体，内部不存在任何业务逻辑，通过DTO把内部的领域对象与外界隔离

event（事件）：事件目录包括两个子目录：publish和 subscribe。

publish目录主要存放微服务内领域事件发布相关代码。

subscribe目录主要存放微服务内聚合之间或外部微服务领域事件订阅处理相关代码

为了实现领域事件的统一管理，微服务内所有领域事件（包括应用层和领域层事件）的发布和订阅处理都统一放在应用层。

以类命名规范publish和 subscriber，一个聚合存在一个Publisher和一个 Subscriber。

跳脱于domain层，由applicationService调用，可直接对接底层数据库进行数据查询（用于联表，封装数据表对象等等场景），即对领域驱动设计的一种补偿手段，常用于List数据查询、Page数据查询

service（应用服务）：这里的服务是应用服务。应用服务对多个领域服务或外部应用服务进行封装、编排和组合，对外提供粗粒度的服务。

领域层（domain）代码模型

微服务领域层包括一个或多个聚合代码包。标准的聚合代码模型包括：dmo、repo和service三个子目录。

domain

aggregate00

dmo

Dl event

repo

service

Caggregate01

dmo

b event

Drepo

b service

aggregate（聚合）：聚合代码包的根目录，实际项目中以实际业务属性的名称来命名。聚合定义了领域对象之间的关系和边界，实现领域模型的内聚。

dmo（domainobject缩写，领域对象）：存放实体（含聚合根、实体和值对象，可通过分包区分，如entity-实体、valueobject-值对象）相关代码。同一实体所有相关的代码（含对同一实体类多个对象操作的方法，如对多个对象的count等）都放在一个实体类中。

service（领域服务）：存放对多个不同实体对象操作的领域服务代码。这部分代码以领域服务的形式存在，在设计时一个领域服务对应一个类。

repo（repository缩写，仓储）：存放聚合对应的查询或持久化领域对象的代码，通常包括仓储接口和仓储实现方法。存放聚合对应的仓储接口（抽象化接口，具体实现由infrastructure层依赖倒置实现）。为了方便聚合的拆分和组合，我们设定一个原则：一个聚合对应一个仓储。

event（事件）：存放事件实体定义属干领域内部罗辑详情可参照DDD事件驱动说明文档

<!-- 来源：2024-11-01 083453#IMG_6013.JPG -->

驱动设计）文档DDD代码结构模型

·aggregate（聚合）：聚合代码包的根目录，实际项目中以实际业务属性的名称来命名。聚合定义了领域对象之间的关系和边界，实现领域模型的内聚。

dmo（domain object 缩写，领域对象）：存放实体（含聚合根，实体和值对象，可通过分包区分，如cntity-实体、valueobject-值对象）相关代码。同一实体所有相关的代码（含对同一实体类多个对象操作的方法，如对多个对象的count等）都放在一个实体类中。

·repo（repository缩写，仓储）：存放聚合对应的查询或持久（化令领域对象的代码，通常包括仓储接口和仓储实现方法。存放聚合对应的仓储接口（抽象化接口，具体实现由infrastructure层依赖倒置实现）。为了方便聚合的拆分和组合，我们设定一个原则：一个聚合对应一个仓储。

event（事件）：存放事件实体定义，属于领域内部逻辑，详情可参照DDD 事件驱动说明文档。

outside（对外服务）：存放调用对外服务接口。当业务内聚于domain层时，存在一些对第三方服务的调用（注：区别于application层的业务编排），此时可以将接口放置于次，达到 domain业务内聚的效果。里面放置的接口类以outservice 结尾命名。

基础层（infrastructure）代码模型

基础层代码模型包括：config和util两个子目录。

B infrastructure

config

persistent

config：主要存放配置相关代码。

persistent（持久化）：底层持久化基础，可根据具体项目情况选择持久化方式（如mysql：mybatis、hibernate等）

util：主要存放平台、开发框架、消息、数据库、缓存、文件、总线、网关、第三方类库、通用算法等基础代码，可为不同的资源类别建立不同的子目录，后续持续补充。

依赖倒置层（di）代码模型

依赖倒置层通常情况下用于Application层、Domain层的依赖倒置实现

Bapplication

domain

·application：application层依赖倒置实现，可创建聚合进行分包

·domain：domain层依赖倒置实现，可创建聚合进行分包，常见依赖倒置实现：依赖repo接口，repo仓储接口具体实现

zhaopin.demo.ddd

application

<!-- 来源：2024-11-01 083459#IMG_6014.JPG -->

3、ZHAOPIN DDD 目录框架示例aggregate00.repoimplaggregate01

aggregate00

aggregate00

subscribe

aggregate01

zhaopin.demo.ddd

application

gnd

assembler

service

infrastructure

message

application

owpn

domain

D service

D interfaces

b config

Cdomain

总目录结构如下：

01P

总目录框架

!P
