# Series 1 - Table of Contents
* [1 UnsafeCountdownEvent](#1-unsafecountdownevent)
* [2 PacketBuilder](#2-packetbuilder)
* [3 TransferQueue](#3-transferqueue)
* [4 Task-based Asynchronous Pattern](#4-task-based-asynchronous-pattern)
* [5 Task parallel library](#5-task-parallel-library)

## 1 UnsafeCountdownEvent

## 2 PacketBuilder
Implement in either C# or Java, based on explicit or implicit monitors, the packet builder synchronizer, which groups messages, delivered individually by producer threads in packets, to deliver to consumer threads. It has the following signature:

```csharp
public class PacketBuilder<T> {   
    public PacketBuilder(int packetSize);   
    public void PutMessage(T message);   
    public List<T> TakeMessagePacket(int timeout); 
}
```
Method `PutMessage` is called by the producer threads to deliver messages to the synchronizer and never blocks the calling thread.
When the sent message completes a packet (with packetSize messages) and a blocked thread exists, the message packet should be delivered to the thread that has been blocked the longest. Messages sent with `PutMessage` should never be discarded.

The method `TakeMessagePacket` is used to retrieve the next message packet and:
* Returns the reference to the list that contains the packet messages if successful.
* Returns null if the waiting time exceeds the `timeout`.
* Throws a `ThreadInterruptedException` when the wait is interrupted.

## 3 TransferQueue

## 4 Task based asynchronous pattern

## 5 Task parallel library