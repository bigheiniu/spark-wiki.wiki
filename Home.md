## 青云 Spark 使用简易入门 ##

从两个方面介绍: 1. spark 基本使用; 2. 青云 spark 集群使用

### 1. spark 基本使用

* spark 简介: 
     spark 是基于内存计算的分布式计算引擎; 相比于传统的单机系统, 如 老师的服务器, 他的计算任务是分发给多台机器, 计算任务完成后, 将结果汇总 (三个臭皮匠赛过诸葛亮); 相比于 hadoop 的 MapReduce, 他的运算中间结果是存储在内存上, 避免硬盘 IO 的耗时. 
     spark 中有两个很重要的概念, __RDD__(Resilient Distributed Datasets) 和 __DAG__(有向无环图). 
     
     [RDD](https://www.zhihu.com/question/37437257?sort=created) 是 spark 提供的一个分布式运算的一个封装, 将一个大任务分成 partitions 数量个小任务, 分发给集群去运算. 通过 RDD , 用户在编程中还是像操作一个物体, 但是在底层实现上 大块的数据 被分成 多块小数据 运算在不同的机器上. 而关于 RDD 的操作, 例如 map, filter, flatmap 这种 transform 操作 以及 count, aggregate 这种 action 操作. 这两种操作的不同就是, transform 是 lazy 的, 运行结果不会在执行完命令后立即出现; 而 action 系列的操作, 操作结果会在命令执行完后存储在内存中去.
``` Scala
    
    //rdd2 类型是 RDD[Int], 这里执行的操作是将 rdd2 所有元素乘2
    // 因为是 transform 操作, 并没有将运算的结果存储在内存中去
    RDD rdd1 = rdd2.map(arr => arr * 2)
   //而对于 action 操作, 会实际产生结果, 并将结果存储在内存中   
    Int ans = rdd2.count() 
 
```


