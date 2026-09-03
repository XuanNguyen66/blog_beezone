---
title: "Linux File Sharing"
---

{{< figure src="image1.png" 
class="my-custom-class" width="100%" >}} <br>

### Descriptor Table

Each process is allocated its own separate table by the kernel.

As everyone is likely familiar with the 'Everything is a file' philosophy, whenever a process requests to open a resource, the kernel handles it uniformly and returns a file descriptor number.

This index does not contain the actual file content; rather, it points to the File Table.

### File Table

This is a system-wide table that keeps track of all open files across all processes. Each row in this file table is considered an entry and contains three core pieces of information:

File table entry structure:

-   Current file position (file offset): The current read/write position.

-   Reference count: A counter tracking how many File Descriptors (FDs) from various processes are pointing to this entry.

-   Pointer to v-node table: A pointer directed to the v-node/i-node table, which contains the actual metadata and information of the file on the disk.

### The Reference Count Mechanism

This counter helps the kernel decide when to retain or remove a file's state information from memory.

Specifically, an entry is only removed from the file table when its refcount drops to 0, meaning no processes are using this file anymore. At that point, the kernel will delete that entry from the file table.

{{< figure src="image2.png" 
class="my-custom-class" width="100%" >}} <br>

### V-node table

This is where the actual physical information of the file on the disk is stored.

No matter how many processes open the same file, there is only a single v-node (or i-node) entry representing that file in the v-node table.

## No Sharing File

-   Two processes open two different files

{{< figure src="image3.png" 
class="my-custom-class" width="100%" >}} <br>

When two processes open two different files, in the file table, two different entries will be created, referencing two separate v-nodes.

-   A single process opens multiple files

{{< figure src="image5.png" 
class="my-custom-class" width="100%" >}} <br>

{{< figure src="image6.png" 
class="my-custom-class" width="100%" >}} <br>

```C
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>

int main() {
    int fd1 = open("foobar1.txt", O_RDONLY);
    int fd2 = open("foobar2.txt", O_RDONLY);

    char buff[1024];
    ssize_t read_buff;

    while ((read_buff = read(fd1, buff, sizeof(buff))) > 0) {
        write(STDOUT_FILENO, buff, read_buff);
    }

    printf("\n");

    while ((read_buff = read(fd2, buff, sizeof(buff))) > 0) {
        write(STDOUT_FILENO, buff, read_buff);
    }

    printf("\n");

    close(fd1);
    close(fd2);
    
    return 0;
}

```

## Independent File Sharing

{{< figure src="image4.png" 
class="my-custom-class" width="100%" >}} <br>

When two processes open the same file, Process A current file position does not affect Process B, but both point to the same v-node.

{{< figure src="image7.png" 
class="my-custom-class" width="100%" >}} <br>

There are two entries in the file table, but they pointer to the same v-node on disk.

-   Process A

```C

#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>  

int main(){
   int fd1 = open("foobar.txt", O_RDONLY);
   char buff[1024];
   ssize_t read_buff;

    while ((read_buff = read(fd1, buff, sizeof(buff))) > 0) {
        write(STDOUT_FILENO, buff, read_buff);
    }
    printf("\n");
    close(fd1);
}

```


-   Process B

```C

#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>  

int main(){
   int fd2 = open("foobar.txt", O_RDONLY);
   char buff[1024];
   ssize_t read_buff;

    while ((read_buff = read(fd2, buff, sizeof(buff))) > 0) {
        write(STDOUT_FILENO, buff, read_buff);
    }
    printf("\n");
    close(fd2);
}

```

## Inherited File Sharing

{{< figure src="image8.png" 
class="my-custom-class" width="100%" >}} <br>

{{< figure src="image.png" 
class="my-custom-class" width="100%" >}} <br>


```C

#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>
#include <stdlib.h>

int main(){
    int fd1;
    char c;

    fd1 = open("foobar.txt", O_RDONLY, 0);

    if(fork() == 0){
        read(fd1, &c, 1);
        printf("Child read text = %c\n", c);
        off_t offset_f1 = lseek(fd1, 0, SEEK_CUR);
        printf("Current file offset of child = %ld\n", offset_f1);
        printf("\n");
    
        exit(0);
    }

    sleep(1);

    read(fd1, &c, 1);
    printf("Parent read text = %c\n", c);

    off_t offset_f1 = lseek(fd1, 0, SEEK_CUR);
    printf("Current file offset parent = %ld\n", offset_f1);

    
    pause();

    close(fd1);
    
    return 0;
}
```

Child read text = H
Current file offset of child = 1

Parent read text = e
Current file offset parent = 2

Unlike calling open() twice independently, which creates two separate File Table entries, when fork() is called, the child process duplicates the parent's entire Descriptor Table.

This means the file descriptors (fds) of both processes now point to a SINGLE shared File Table entry in the kernel. The file state is completely shared: the refcnt (reference count) increases to 2, and any operation modifying the file offset by one process will immediately affect the other.

For more details on fork() and exec(), check out this post: [Link].

---

The Descriptor Table is maintained per process, mapping to an entry within the kernel's File Table.

Each **open()** call creates a new entry in the File Table. This entry stores the state of a specific open operation—such as the file offset, status flags, and a reference count used to determine when to free the entry from memory. This mechanism allows multiple descriptors or processes to share a state when necessary (as seen with fork() above) and acts as the target object for system calls like read() and write().

Finally, the V-node represents the actual file on the filesystem, containing metadata and links to the physical data on disk.

Decoupling these three layers enables the kernel to manage resources centrally, supports flexible state sharing, and prevents information duplication across processes.