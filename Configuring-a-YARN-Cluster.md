Before we start, here's an analogy for the problem we're going to solve.

[I Love Lucy - The Chocolate Factory](https://www.youtube.com/watch?v=D6LUg-siJVs)

![Lucy in the Chocolate Factory](https://github.com/DennisDawson/cloudera-onramp/blob/master/img/chocolateFactory.png)

Lucy (processor) is wrapping (storing) chocolates (data) passing by on a conveyor belt (throughput).

Lucy can handle a limited number of chocolates within a certain amount of time. If the chocolates pass by more quickly than she can catch them, some fall to the floor or end up in her hat. In MapReduce terms, when throughput exceeds processing capacity there is data loss.

To handle additional throughput, you can add more Lucys. However, there is a threshold where no more Lucys will fit on one conveyor belt. You can add more conveyor belts to fit more Lucys, until they can handle all throughput.

If you have too many Lucys, you'll be paying them to stand around, waiting for chocolates to pass by. So there is a sweet spot (pun intended) where you will have just enough Lucys to handle the throughput without Lucys standing around doing nothing. That is the goal of "tuning" your system.

#Elements of the HDFS Cluster

To process MapReduce information, you need resources for CPU, memory, and storage.

* A *vcore* is a logical unit of processing power, equal to a physical CPU core or a hyperthreaded virtual CPU core.

* A *container* is a temporary allocation of vcore and memory resources to perform a specific job.

* A *spindle* is a unit of hard disk storage.

A *DataNode* is a server host that runs containers.

Each job has an *ApplicationMaster* that requests containers configured with optimal resources from the available pool of vcores and memory.

A *NodeManager* is a worker daemon that launches ApplicationMasters and containers.

A *ResourceManager* is a master daemon that queues up submitted jobs, assigns an ApplicationMaster to run each job, and allocates resources sufficient to complete each job.

# Configuring a DataNode

When you configure a DataNode, it might seem like more is always better: more memory, more vcores, more disks. In practice, you want to optimize your system based on the maximum capacity of one of those three elements.


