## Topics
1. Gitlab/Github/Bitbucket
1. Confluence
   * PRD splited （to Gitlab wiki）?
   * status自动更新？
1. CI (Jenkins/Gitlab CI/Bamboo)
   * macOS/Windows系统支持
   * 集群（多节点）支持
   * 调度
   * pipline
1. Nexus
1. LDAP
1. LSB
1. canary
1. OpenStack (or Vagrant?)
1. Docker
1. Kubernetes
1. Spring Cloud
1. Dingding Talk (OpenAPI)
1. DB/Cache/MQ monitoring and analysis ?
1. MySQL: ProxySQL/TDDL/tair/sharding-jdbc
1. dalgen
1. MongoDB (GUI client：MongoVUE, MongoBoost, Robomongo)
1. Redis
1. HBase
1. Cassandra
1. Swift
1. Kotlin
1. 小程序
1. iOS
1. Android
1. App UT
1. H5: React, Vue, React Native
1. H5 UT
1. Fis3
1. Spring boot admin
1. Log Collection: kafka, ELK, EFK
1. RocketMQ vs. RabbitMQ?
1. Service UT: MockMVC
1. CDN (not enough)
1. 概念设计、逻辑设计、物理设计
1. 异地容灾、异地多活
1. Code analysis: codecov, findbugs, IDEA built-in, …
1. Code coverage: Coco/imagix/bullseye (or alike)

## Apsara项目的Code/Issues/Projects/Wiki使用规范初稿（兼Github使用规范探索）
1. Code结构：每个主题对应一个项目/子目录。
1. Code子目录和Projects下的项目一一对应。
1. 原先每天在微信中罗列TODO改用Projects中的kanban方式。
1. 先建issue再写代码，创建issue时指定所属的project。Apsara中issue同时也是TODO，但TODO可以不是issue。
1. Issue和kanban更新时发送notification（待确认，应该没问题）。*疑问：kanban如何自动更新？*
1. 知识点文档统一放到Wiki。不要放到Code repo中。