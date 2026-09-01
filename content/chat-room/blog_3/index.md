---
title: "IPC: Shared Memory & Pipe"
---
Since processes operate within their own Virtual Address Space, the kernel must implement Inter-Process Communication (IPC) mechanisms like pipes, message queues, sockets, and shared memory to allow data exchange.

# Shared Memory
Before calling fork(), the parent process uses mmap to allocate a memory region with the MAP_SHARED and MAP_ANONYMOUS flags so that both the parent and child processes can map directly into the allocated memory space.

{{< figure src="sharedmemory.png" 
class="my-custom-class" width="100%" >}} <br>

# Pipe

By default, pipes operate in half-duplex mode. Before the parent calls fork(), each child is intended to have its own separate pipe. With every fork(), the child process inherits the entire notify_pipes array. If MAXCLIENT = 100, each spawned child will carry 200 File Descriptors (FDs)—the vast majority belonging to other clients whose read ends it never uses. Since Linux restricts a single process to a maximum of 1024 open File Descriptors, setting MAXCLIENT = 1000 would burden the child with 2000 FDs (mostly from previously spawned children). Therefore, we need to check MAXCLIENT here and pre-allocate pipes for all valid clients.

```C
for (int i = 0; i < MAXCLIENT; i++) {
        if (pipe(notify_pipes[i]) < 0) {
            perror("Pipe failed");
            exit(1);
        }
}

void hello_client(int connfd, session_table *session) {
    char client_name[50];
    int client_idx = -1;

    if (handle_client_login(connfd, session, client_name, &client_idx) == 0) {

        for(int i = 0; i < MAXCLIENT; i++){
            if(i == client_idx){
                close(notify_pipes[i][1]);
            } else{
                close(notify_pipes[i][0]);
            }
        }

        client_chat_loop(connfd, session, client_name, client_idx);
    }
}
```

{{< figure src="image_2.png" 
class="my-custom-class" width="100%" >}} <br>

For further reading, refer to Advanced Programming in the UNIX Environment, page 570.

{{< figure src="image_3.png" 
class="my-custom-class" width="100%" >}} <br>

For MAXCLIENT = 4, this results in 8 pairs (4 × 2 = 8), corresponding to pipe 1 through pipe 4.

{{< figure src="image_4.png" 
class="my-custom-class" width="100%" >}} <br>
{{< figure src="image_5.png" 
class="my-custom-class" width="100%" >}} <br>

For itself (NODE 631089): It retains the read end 6r, while the write end 7w is discarded.
For other nodes: It retains the write ends 5w (to send to Client 0), 9w (to send to Client 2), and 11w (to send to Client 3).

Since **fork()** creates duplicate FDs in each process, closing an FD in Child A only removes that FD within Child A, without affecting other FDs that Child A still holds.

If we have a shared memory region common to all processes, what happens if process A and process B write to this shared memory simultaneously? Or what if process A sends a message intended for process C, but process B ends up reading it through this shared memory instead? What if process A and process B register a number into shared memory at the exact same time? I think this is the time to explore Synchronization and the semaphore technique.