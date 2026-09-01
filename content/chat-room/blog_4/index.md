---
title: "Synchronization: Semaphore"
---


In the Chat Room, processes use shared memory to exchange messages.
However, shared memory also introduces a new issue: multiple processes can access the same data region simultaneously.
For example, suppose process A is writing a message to shared memory while process B is concurrently reading from or writing to that same data region. Without a synchronization mechanism, data could be misread or overwritten.
So, how do we ensure that only the appropriate process is allowed to access the data region at any given time?
That is when we explore Semaphores.
A semaphore can be used as a synchronization mechanism between processes to control which process is allowed to access shared memory at a given time.
In the Chat Room, I use semaphores to protect read/write operations on shared memory.

## How do semaphores work? 

{{< figure src="image1.png" 
class="my-custom-class" width="100%" >}} <br>

A semaphore is like a ticket box; it is a non-negative integer. For example, consider a cinema room with only one seat and one valid ticket to enter. If the ticket is currently in use, the person who arrives later must wait outside until the current user returns the valid ticket so the next person can use it. The number of seats is represented by **s**.

{{< figure src="image2.png" 
class="my-custom-class" width="100%" >}} <br>

Example: s = 1;

{{< figure src="image3.png" 
class="my-custom-class" width="100%" >}} <br>

There are two types of semaphores: **binary semaphores** and **counting semaphores**. <br>
A binary semaphore can be understood as having a value of only 0 or 1. Meanwhile, a counting semaphore can be thought of as pre-allocating a specific number of valid tickets.

## Applying <br>

```C
    if(sem_init(&session->mutex, 1, 1) < 0){
        perror("Initinial semaphore failed");
        exit(1);
    }
```

This function initializes the semaphore with three parameters:

-   The first parameter is the address of the semaphore variable to be initialized.
-   The second parameter can be 0, meaning the semaphore is only used to synchronize threads within the same process. However, since we are utilizing process concurrency here, we set it to 1 to notify the operating system that this semaphore will be shared among processes.
-   The final parameter is the initial number of allocated 'permits', which is 1. In this use case, it acts as a binary semaphore: only holding a state of 0 or 1.

```C
    void P(sem_t *s){
        sem_wait(s);
    };
    void V(sem_t *s){
        sem_post(s);
    }
``` 
<br>

-   wait() acquires access
-   post() releases access

```C
int handle_client_login(int connfd, session_table *session, 
                        char *client_name_out, int *client_idx_out) 
{
    char welcome_home[] = "Welcome to land chat\n";
    write(connfd, welcome_home, strlen(welcome_home));
    
    char new_client[50];
    memset(new_client, 0, sizeof(new_client));
    ssize_t name_clientlen = recv(connfd, new_client, sizeof(new_client) - 1, 0);

    if (name_clientlen <= 0) {
        if (name_clientlen < 0) perror("ERR");
        return -1;
    }

    size_t index = strcspn(new_client, "\r\n");
    new_client[index] = '\0';

    int num_client = sizeof(array_client) / sizeof(array_client[0]); 
    int found_client = 0;
    int client_idx = -1;

    for (int i = 0; i < num_client; i++) {
        if (strcmp(new_client, array_client[i]) == 0) {
            char buf_wel[256]; 
            snprintf(buf_wel, sizeof(buf_wel), "Welcome to land chat %s\n", 
                    new_client);
            send(connfd, buf_wel, strlen(buf_wel), 0);

            found_client = 1;
            client_idx = i;
            break;
        } 
    }

    if (!found_client) {
        char buf_err[256];
        snprintf(buf_err, sizeof(buf_err), "Not find client %s\n", 
                new_client);
        send(connfd, buf_err, strlen(buf_err), 0);
        return -1;
    }

    P(&session->mutex);
    snprintf(session->session_client[client_idx].client_name, 
             sizeof(session->session_client[client_idx].client_name), "%s", new_client);
    memset(&session->msg_store[client_idx], 0, sizeof(message_t));
    V(&session->mutex);

    strncpy(client_name_out, new_client, 50);
    *client_idx_out = client_idx;

    return 0;
}

// save message client
int write_msg(char *source_client, char *dest_client, 
              char *text_msg, session_table *session){
    int i;
    int susucess_idx = -1;
    
    P(&session->mutex);
    for (i = 0; i < MAXCLIENT; i++) {
        if (strcmp(session->session_client[i].client_name, dest_client) == 0) {
            snprintf(session->msg_store[i].from, 
                    sizeof(session->msg_store[i].from), "%s", source_client);
            snprintf(session->msg_store[i].to, 
                    sizeof(session->msg_store[i].to), "%s", dest_client);
            snprintf(session->msg_store[i].text, 
                    sizeof(session->msg_store[i].text), "%s", text_msg);
            
            susucess_idx = 0;

            char event_trigger = 'E';
            write(notify_pipes[i][1], &event_trigger, 1);
            break;
        }
    }
    V(&session->mutex);
    return susucess_idx;
}


int read_message(const char *client_name, message_t *out_msg, session_table *session) {
    int i;
    int has_msg = 0;

    P(&session->mutex);

    for (i = 0; i < MAXCLIENT; i++) {
        if (strcmp(session->session_client[i].client_name, client_name) == 0) {
            if (strlen(session->msg_store[i].text) > 0) {
                *out_msg = session->msg_store[i];
                session->msg_store[i].text[0] = '\0'; 
                has_msg = 1;
            }
            break;
        }
    }
    V(&session->mutex);

    return has_msg;
}
```

In the current approach, each child process must handle two I/O sources: data from the client via **connfd**, and messages from other processes via **pipe_read_fd**.

If **recv()** and **read()** are called sequentially, one system call might block, preventing the process from handling the other I/O source.

Therefore, I need a mechanism that allows the process to wait on multiple file descriptors simultaneously. This is where I start exploring **I/O Multiplexing**, beginning with **select()**.

