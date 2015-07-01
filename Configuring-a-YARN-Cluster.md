Before we start, here's an analogy for the problem we're going to solve.

![Lucy in the Chocolate Factory](https://github.com/DennisDawson/cloudera-onramp/blob/master/img/chocolateFactory.png)

[I Love Lucy - The Chocolate Factory](https://www.youtube.com/watch?v=D6LUg-siJVs)

Lucy is wrapping chocolates. She has two hands (processing), wrappers (storage), and a conveyor belt (throughput). One Lucy can handle a limited amount of throughput. If the chocolates pass by more quickly than she can catch them, some of them will fall on the floor (or end up stuck in her hat). In CDH terms, when throughput exceeds processing capacity there is data loss.

To handle additional throughput, you can add more Lucys. However, there is limited space on the conveyor belt, so there will be a threshold where no more Lucys will fit on one conveyor belt. You can add more conveyor belts to fit more Lucys.

If you have too many Lucys, you'll be paying them to stand around, waiting for chocolates to pass by. So there is a sweet spot (pun intended) where you will have just enough Lucys to handle the throughput without Lucys standing around doing nothing.

#Configuring Containers

