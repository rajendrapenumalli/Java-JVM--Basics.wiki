Welcome to the Java-JVM--Basics wiki!

***

### JVM - Java Virtual Machine 
JVM has two primary jobs:
1. Executes Code
1. Manages Memory
   
This includes: Allocating memory from  the OS, Managing Java allocation including heap compaction, Removal of garbage objects.

### Garbage Collection
An object is created in the heap and is garbage-collected after there are no more references to it. 

### JVM Heap:
Java Heap is divided into 3 generations: Young(Eden), Old(Tenured), and Permanent.

### 2 separate  threads for GC
1. Java has 2 separate  threads for GC, one each for young(minor GC) and old generation(major GC)
1. The minor GC (smaller pause, but more frequent) occurs to clean up garbage in the young generation
1. The major GC (larger pause, but less frequent) cleans up the  garbage  in the old  generation
1. If the major GC too fails to free required memory, the JVM increases the current memory to help create new object
1. This whole  cycle  can go on till the current memory reaches the MaxMemory for the JVM (default is 64MB for client JVM), after which JVM throws OutOfMemory Error.

### References:
1. https://dzone.com/articles/java-performance-tuning
