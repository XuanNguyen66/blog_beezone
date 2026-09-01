---
title: "Connection listenfd, accept(), connfd"
---

```C
int main(int argc, char **argv){
    int listenfd, connfd;
    socklen_t clientlen;
    struct sockaddr_storage clientaddr;
    client_t client;

    if(argc != 2){
        fprintf(stderr, "usage: %s <port>\n", argv[0]);
        exit(0);
    }

    signal(SIGCHLD, sigchld_handler);

    listenfd = opent_listenfd(argv[1]);

    session_table *session = mmap(NULL, sizeof(session_table) , PROT_READ 
    | PROT_WRITE, MAP_SHARED | MAP_ANONYMOUS, -1, 0);

    if(session == MAP_FAILED){
        perror("Allocate memory failed");
        exit(1);
    }

    if(sem_init(&session->mutex, 1, 1) < 0){
        perror("Initinial semaphore failed");
        exit(1);
    }

    memset(session->session_client, 0, sizeof(session->session_client));

    for (int i = 0; i < MAXCLIENT; i++) {
        if (pipe(notify_pipes[i]) < 0) {
            perror("Pipe failed");
            exit(1);
        }
    }

    while (1)
    {
        clientlen = sizeof(struct sockaddr_storage);
        connfd = accept(listenfd, (struct sockaddr *)&clientaddr, 
        &clientlen);
        
        if(fork() == 0){
            close(listenfd);
            hello_client(connfd,session);
            close(connfd);
            exit(0);
        }
        close(connfd);
    }
    
}
```

## Why listenfd and connfd?

{{< figure src="connection-accepects1.png" 
class="my-custom-class" width="100%" >}}

{{< figure src="connection-accepects2.png" 
class="my-custom-class" width="100%" >}}

{{< figure src="connection-accepects3.png" 
class="my-custom-class" width="100%" >}}

One can think of listenfd as a receptionist standing at the front desk and connfd as a designated waiter assigned when a customer arrives. listenfd is used solely to wait for new connections, while connfd is used to communicate with a specific client.

```C

int opent_listenfd(char *port){
    struct addrinfo hints, *listp, *p;
    int listenfd, optval = 1;

    memset(&hints, 0, sizeof(struct addrinfo));
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE | AI_ADDRCONFIG | AI_NUMERICSERV;

    getaddrinfo(NULL, port, &hints, &listp);

    for(p = listp; p; p->ai_next){
        if((listenfd = socket(p->ai_family, p->ai_socktype, 
            p->ai_protocol)) < 0){
            continue;
        }
        setsockopt(listenfd, SOL_SOCKET, SO_REUSEADDR, 
        (const void *)&optval, sizeof(int));

        if(bind(listenfd, p->ai_addr, p->ai_addrlen) == 0){
            break;
        }
        close(listenfd);
    }
    freeaddrinfo(listp);
    if(!p) return -1;
    if(listen(listenfd,LISTENQ) < 0){
        close(listenfd);
        return -1;
    }
    return listenfd;    
}

```

You can read more about the socket interface and the Client-Server model applied here.
https://www.geeksforgeeks.org/c/socket-programming-cc/

To continue, listenfd is used to wait for new connections, whereas connfd represents a specific connection. Once connfd is established, the server spawns a new process to serve that client. However, when each client is handled by its own process, how do these processes communicate with one another? This is also the issue I will explore in the next section.