---
title: "I/O Multiplexing: select()"
---

## Blocking and Non-Blocking

https://www.geeksforgeeks.org/operating-systems/blocking-and-nonblocking-io-in-operating-system/


## Why do we need to wait on multiple FDs?
In the chat room's child process, there are at least two FDs that need to be monitored:

-   connfd: The client sends messages.

-   pipe_read_fd: Other processes send messages.

If we use two system calls, recv(connfd) and read(pipe_read_fd), sequentially, it is highly likely that recv(connfd) could block indefinitely → preventing execution from reaching read().

How can a process wait on multiple FDs at the same time? → I/O multiplexing.

## Select()

select() does not make the FDs non-blocking. I/O operations can still be blocking, but instead of calling recv() on each FD and potentially getting stuck on one, the process lets the kernel monitor multiple FDs and is only awakened when an FD becomes ready.

Like a waiter: instead of standing at one table waiting for a request, the waiter can observe multiple tables and serve the one that needs attention first.

select() allows the process to instruct the kernel to monitor a set of file descriptors and block until one or more FDs become ready for the specific type of I/O we are interested in.

## Applying

We pass the set of file descriptors to the kernel via an **fd_set**.

Conceptually: 0 means the FD is not ready, and 1 means the FD is ready for reading. 

Note that this is just an illustration of **fd_set** for the article, not how **select()** literally returns an array of 0 and 1 to the user.

We then register FD 3 for the **client socket** and FD 4 for the **pipe_read_fd**

{{< figure src="image1.png" 
class="my-custom-class" width="100%" >}} <br>

```C
void client_chat_loop(int connfd, session_table *session, 
                        char *client_name, int client_idx) {
    fd_set read_fds;
    int pipe_read_fd = notify_pipes[client_idx][0];
    int max_fd = (connfd > pipe_read_fd) ? connfd : pipe_read_fd;
    char buf[MAXLINE];
    int n;

    while (1) {
        FD_ZERO(&read_fds);
        FD_SET(connfd, &read_fds);       
        FD_SET(pipe_read_fd, &read_fds); 

        int activity = select(max_fd + 1, &read_fds, NULL, NULL, NULL);

        if (activity < 0 && errno != EINTR) {
            perror("select error");
            break;
        }

        if (FD_ISSET(connfd, &read_fds)) {
            n = recv(connfd, buf, MAXLINE - 1, 0);
            if (n <= 0) break; 
            
            buf[n] = '\0';
            buf[strcspn(buf, "\r\n")] = '\0';

            if (strncmp(buf, "MSG|", 4) == 0) {
                char dest[50], text[MAXLINE];
                if (sscanf(buf + 4, "%49[^|]|%511[^\n]", dest, text) == 2) {
                    write_msg(client_name, dest, text, session); 
                }
            }
        }

        if (FD_ISSET(pipe_read_fd, &read_fds)) {
            char dummy;
            read(pipe_read_fd, &dummy, 1);
            
            message_t out_msg;
            if (read_message(client_name, &out_msg, session) == 1) {
                char fwd_msg[sizeof(out_msg.from) + 
                            sizeof(out_msg.text) + 64];

                snprintf(fwd_msg, sizeof(fwd_msg), "\n[Message %s]: %s\n", 
                            out_msg.from, out_msg.text);
                send(connfd, fwd_msg, strlen(fwd_msg), 0);
            }
        }
    }
}
```

Why do we need max_fd + 1 in int activity = select(max_fd + 1, &read_fds, NULL, NULL, NULL);?

select() takes the first parameter as nfds, which is the number of file descriptors that need to be checked, starting from FD 0. Therefore, if the highest FD is 4, we pass 4 + 1 = 5 so that the kernel checks FDs 0, 1, 2, 3, and 4, as shown in the fd_set illustration above.