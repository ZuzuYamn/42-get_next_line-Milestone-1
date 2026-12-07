*This project has been created as part of the 42 curriculum by jyammine.*



# get_next_line



## Description

**get_next_line** is a C programming project in the 42 curriculum focused on implementing a function that reads and returns a single line at a time from a file descriptor.



The goal is to deepen understanding of **static variables**, **dynamic memory allocation**, **file descriptors**, and **buffer management** in C. By calling `get_next_line(int fd)` in a loop, a program can read a text file, standard input, or any valid stream line by line until EOF—regardless of the defined `BUFFER_SIZE`.



### Features

* **Mandatory Part:** Reads from a single file descriptor, returning one line per call (including the terminating `\n`, except at EOF if the file does not end with a newline).

* **Bonus Part:** Manages **multiple file descriptors simultaneously** using a single static variable, allowing interleaved reads across different files without losing the reading state of any descriptor.



---



## Instructions



### Files Included

| Part | Files |
| :--- | :--- |
| **Mandatory** | `get_next_line.c`, `get_next_line_utils.c`, `get_next_line.h` |
| **Bonus** | `get_next_line_bonus.c`, `get_next_line_utils_bonus.c`, `get_next_line_bonus.h` |



### Compilation

Compile the source files with your own `main.c` using `-Wall -Wextra -Werror` and optionally define `BUFFER_SIZE` with `-D`:



**Mandatory:**

```bash

cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl

```



**Bonus:**

```bash

cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl_bonus

```



*(If `-D BUFFER_SIZE` is omitted, the default value defined in the header file is used.)*



### Usage Example

```c

#include <fcntl.h>

#include <stdio.h>

#include <stdlib.h>

#include "get_next_line.h"



int main(void)

{

    int     fd;

    char    *line;



    fd = open("test.txt", O_RDONLY);

    if (fd < 0)

        return (1);

    while ((line = get_next_line(fd)) != NULL)

    {

        printf("%s", line);

        free(line);

    }

    close(fd);

    return (0);

}

```



For the **bonus**, include `get_next_line_bonus.h` and alternate calls to `get_next_line(fd1)`, `get_next_line(fd2)`, etc.



---



## Algorithm & Technical Choices



### Core Approach

The function uses a **static stash** (persistent character buffer) to retain leftover bytes read past a newline character between successive calls:



1. **Read & Accumulate:** While the stash does not contain a `\n`, read chunks of `BUFFER_SIZE` bytes from `fd` using `read()` and append them to the stash. Stop when a `\n` is found, `read()` returns `0` (EOF), or `read()` returns `-1` (error).

2. **Extract Line:** Allocate and copy characters from the stash up to and including the first `\n` (or up to `\0` at EOF).

3. **Update Stash:** Store the remaining characters after `\n` in a newly allocated string and free the old stash. If nothing remains, free the stash and set it to `NULL`.

4. **Error & Edge-Case Handling:** Invalid file descriptors (`fd < 0`), non-positive `BUFFER_SIZE`, or failed `read()`/`malloc()` calls safely free allocated memory and return `NULL`.



### Bonus Implementation (Multiple FDs)

To support multiple file descriptors with a single static variable, the stash is implemented as an **array of static pointers** indexed by the file descriptor (`static char *stash[1024]`). Each `fd` maintains its own independent leftover buffer, allowing O(1) access without interfering with other open descriptors.



---



## Resources



### Documentation & References

* `man 2 read` — System call for reading from a file descriptor.

* `man 3 malloc` / `man 3 free` — Dynamic memory allocation and management.




### AI Usage

AI tools were used during this project strictly as a learning aid to clarify concepts around static storage duration, edge-case testing strategies.