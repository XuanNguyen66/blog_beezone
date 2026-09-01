---
title: "Linux File Sharing"
---

{{< figure src="image1.png" 
class="my-custom-class" width="100%" >}} <br>

## User Spacce

### Descriptor Table

Each process is allocated its own separate table by the kernel.

As everyone is likely familiar with the 'Everything is a file' philosophy, whenever a process requests to open a resource, the kernel handles it uniformly and returns a file descriptor number.

This index does not contain the actual file content; rather, it points to the File Table.

## Kernel Spacce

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

{{< figure src="image3.png" 
class="my-custom-class" width="100%" >}} <br>

## Sharing File

{{< figure src="image4.png" 
class="my-custom-class" width="100%" >}} <br>
