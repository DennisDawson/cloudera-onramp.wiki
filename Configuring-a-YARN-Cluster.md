Before we start, here's an analogy for the problem we're going to solve.

[I Love Lucy - The Chocolate Factory](https://www.youtube.com/watch?v=D6LUg-siJVs)

![Lucy in the Chocolate Factory](https://github.com/DennisDawson/cloudera-onramp/blob/master/img/chocolateFactory.png)

Lucy (processor) is wrapping (storing) chocolates (data) passing by on a conveyor belt (throughput).

One Lucy can handle a limited number of chocolates within a certain amount of time. If the chocolates pass by more quickly than she can catch them, some of them will fall on the floor (or end up stuck in her hat).

In MapReduce terms, when throughput exceeds processing capacity there is data loss.

To handle additional throughput, you can add more Lucys. However, there is a threshold where no more Lucys will fit on one conveyor belt. You can add more conveyor belts to fit more Lucys, until they can handle all throughput.

If you have too many Lucys, you'll be paying them to stand around, waiting for chocolates to pass by. So there is a sweet spot (pun intended) where you will have just enough Lucys to handle the throughput without Lucys standing around doing nothing. That is the goal of "tuning" your system.

#Elements of the HDFS Cluster

To process MapReduce information, you need resources for CPU, memory, and storage.

* A *vcore* is a logical unit of processing power, equal to a physical CPU core or a hyperthreaded virtual CPU core.

* A *container* is a temporary allocation of vcore and memory resources to perform a specific job. One container equals one Lucy.

* A *spindle* is a unit of hard disk storage.

Each job has an *ApplicationMaster* that requests containers configured with optimal resources from the available pool of vcores and memory. One ApplicationMaster equals one demanding supervisor.

A *NodeManager* is a worker daemon that launches ApplicationMasters and containers. One NodeManager equals the head of the bon-bon division.

A *ResourceManager* is a master daemon that queues up submitted jobs, assigns an ApplicationMaster to run each job, and allocates resources sufficient to complete each job. One ResourceManager equals Mr. Hershey.

# Configuring a DataNode (a Lucy)

Create a datanode using appropriate hardware for optimal performance.

# 

