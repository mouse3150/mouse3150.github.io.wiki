## 简介
Elastic-Job[介绍](http://elasticjob.io/docs/elastic-job-lite/00-overview/)是一个由当当开源的分布式调度框架，有两个相互独立的子项目Elastic-Job-Lite和Elastic-Job-Cloud组成。Elastic-Job-Lite定位为轻量级无中心化解决方案，使用jar包的形式提供分布式任务的协调服务；Elastic-Job-Cloud采用自研Mesos Framework的解决方案，额外提供资源治理、应用分发以及进程隔离等功能。

本文主要介绍Elastic-Job-Lite，该项目基于开源产品Quartz和Zookeeper及其客户端Curator进行的二次开发。我们从以下几个方面探索Elastic-Job-Lite原理，并进行源码分析：
* 定时调度应用场景；
* 为什么要分布式任务调度；
* Elastic-Job核心概念；
  （1）任务分片，及分片策略
  （2）Elastic-Job特性：弹性伸缩；失效转移；容错处理...
* Elastic-Job源码分析；

## 定时调度应用场景


## 为什么要分布式任务调度


## Elastic-Job核心概念


## Elastic-Job源码分析

### job配置




