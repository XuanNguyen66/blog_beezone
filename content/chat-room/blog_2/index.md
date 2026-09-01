---
title: "Process Concurrency - fork() per client"
---

A chat room uses process concurrency. Each connected client is served by its own process created using `fork()`. This design is quite simple when there is only one client. 

However, a chat room requires multiple clients to be able to talk to one another. So if each client resides in a different process, how will these processes communicate with each other? The first idea is sharing file descriptors. If Process A knows Process B's socket, can it directly use system calls like `send()` or `write()`?


To continue, I created a shared memory region using `mmap()` so that all processes can access the same memory. After `accept()`, each process writes its file descriptor into the shared memory mentioned above. The idea was that other processes would read this value and send data directly to the socket. 

However, this approach failed. Even though other processes could read the file descriptor value from shared memory, they still could not use that value to send data to the client. The reason is that shared memory only helps share data between processes; it does not change the fact that each process maintains its own file descriptor table.

In this article, I explored Linux File Descriptors, which you can read more about if you're interested.

{{< figure src="fd_table1.png" 
class="my-custom-class" width="100%" >}} <br>


{{< figure src="fd_table2.png" 
class="my-custom-class" width="100%" >}} <br>




In other words, i can only share a number, not the access rights to the kernel object that the file descriptor points to.

Each process has its own File Descriptor Table. Therefore, even if two processes happen to have a file descriptor with the value of 4, they can still reference two completely different kernel objects—you can read more about this in Linux File Description.

If we cannot share a file descriptor simply by writing its numeric value to shared memory, how then do processes in a chat server communicate with one another?

I realized that the issue was not about sharing data, but rather about how processes exchange information with each other. That was also when I began exploring Inter-Process Communication (IPC). In the next article, I will continue using Shared Memory but shift my approach. Instead of trying to share file descriptors between processes, I will look into how the kernel provides IPC mechanisms for processes to exchange data safely.