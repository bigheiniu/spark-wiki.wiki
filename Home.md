## 青云 Spark 使用简易入门 ##

从两个方面介绍: 1. spark 基本使用; 2. 青云 spark 集群使用

### 1. spark 基本使用

* spark 简介: 
     spark 是基于内存计算的分布式计算引擎; 相比于传统的单机系统, 如 老师的服务器, 他的计算任务是分发给多台机器, 计算任务完成后, 将结果汇总 (三个臭皮匠赛过诸葛亮); 相比于 hadoop 的 MapReduce, 他的运算中间结果是存储在内存上, 避免硬盘 IO 的耗时. 
     spark 中有两个很重要的概念, __RDD__(Resilient Distributed Datasets) 和 __DAG__(有向无环图). 
     
     [RDD](https://www.zhihu.com/question/37437257?sort=created) 是 spark 提供的一个分布式运算的一个封装, 将一个大任务分成 partitions 数量个小任务, 分发给集群去运算. 通过 RDD , 用户在编程中还是像操作一个物体, 但是在底层实现上 大块的数据 被分成 多块小数据 运算在不同的机器上. 而关于 RDD 的操作, 例如 map, filter, flatmap 这种 transform 操作 以及 count, aggregate 这种 action 操作. 这两种操作的不同就是, transform 是 lazy 的, 运行结果不会在执行完命令后立即出现; 而 action 系列的操作, 操作结果会在命令执行完后存储在内存中去.
 ![rdd Image](http://erikerlandson.github.io/assets/images/rdd_scan/rdd_scan_5.png)

``` Scala
    
    //rdd2 类型是 RDD[Int], 这里执行的操作是将 rdd2 所有元素乘2
    // 因为是 transform 操作, 并没有立即执行操作, 仅仅是将这个 transform 行为存储到图中, 等待 action 进行计算
    RDD rdd1 = rdd2.map(arr => arr * 2)
   //而对于 action 操作, 会实际产生结果, 并将结果存储在内存中   
    Int ans = rdd2.count() 
 
```
   

     如果想继续了解 shuffle, RDD 之间的宽依赖, 窄依赖; 以及目前 Spark 官方推荐的 [dataframe](https://spark.apache.org/docs/latest/sql-programming-guide.html) 请移步 [spark](https://spark.apache.org/docs/latest/rdd-programming-guide.html) 官方. 或等待下一步更新.
     下一步介绍 DAG(有向无环图) 的概念, 如果你有使用过 tensorflow, spark 的 dag 和它差不多, 运算并不是马上执行, 而是将运算存储在有向图中, 等待之前提到的 action 动作才执行. 
   ![DAG imagine](https://camo.githubusercontent.com/78dde5b8adba7e9a5c8125bd0ea16a03275b1c0f/687474703a2f2f6465762e736f727461626c652e636f6d2f696d616765732f737061726b2d7265706172746974696f6e2f7265706172746974696f6e5f4441472e706e67)
    __DAG__ 优势在于, spark 内部的引擎会针对用户设计的运算图做一些优化. 可以理解为你输入


``` scala
 
     //输入计算操作
      1 * 4 + 2 * 4
    // spark 会先存储你想要的计算操作, 然后针对计算顺序做一些调整
      (1 + 2) * 4
```
    因为这样, 相比于 hadoop 的 MapReduce, 他能有一个大局观, 知道要进行哪些操作, 并且针对这些操作组合进行优化.
    第一章关于 spark 超简入门结束了, 重点是 "大数据通过 rdd 分成很多小块去执行", 和"操作记录在 dag 中, 在 action 类型的操作才会执行"; 在下一章中将会介绍 spark 青云的资源申请, 登陆端口配置, 运行程序, 资源销毁.