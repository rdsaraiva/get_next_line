*This project has been created as part of the 42 curriculum by roda-fon.*

---

# get_next_line

## Description

The get_next_line project consists of implementing a function in C that reads a file descriptor line by line. Each call to the function returns the next line from the input, including the newline character if present. When there is no more data to read or an error occurs, the function returns NULL.

The main goal of this project is to deepen understanding of low-level input/output operations, dynamic memory management, and the use of static variables. Unlike higher-level languages, C does not provide built-in utilities for line-based reading, so this functionality must be constructed manually using read.

## How It Works

The function follows a simple but strict logic:

- It reads data from the file descriptor using read.
- It stores partial data in a static variable (saved) to persist between calls.
- It continues reading until it finds a newline (\n) or reaches EOF.
- It extracts one line from the accumulated data.
- It updates the stored buffer for the next call.

**Additional functions:**  
Utility functions used to complete this project include `ft_strlen`, `ft_strjoin`, `ft_memcpy`, `ft_strchr` and `ft_memmove`.  
Also, it was needed the implementation of static functions in the main .c document.

All functions follow **La Norme** (42's coding standard) and are compiled with `-Wall -Wextra -Werror`.

---

## Instructions

```c
/* To compile the project, use: */
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 *.c

/* You can adjust BUFFER_SIZE depending on your needs: */
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1024 *.c

/* Example usage: */
int fd = open("file.txt", O_RDONLY);
char *line;

while ((line = get_next_line(fd)) != NULL)
{
    printf("%s", line);
    free(line);
}
close(fd);
```

> ⚠️ Make sure to always free the returned line to avoid memory leaks.

---

## Algorithm Explanation

The core challenge of this project is handling cases where a single call to read does not return a complete line. To solve this, the implementation relies on a persistent buffer using a static variable.

The algorithm works as follows:

1. A static string (saved) stores leftover data between function calls.
2. A temporary buffer reads chunks of size BUFFER_SIZE from the file descriptor.
3. The read content is appended to saved.
4. The process repeats until a newline (\n) is found or the end of file is reached.
5. Once a newline is detected, the function:
   - Extracts the line from saved
   - Updates saved to keep only the remaining data
6. The extracted line is returned.

This approach ensures correctness even when lines span multiple reads.

---

## Justification

This algorithm was chosen because:

- It handles partial reads safely
- It minimizes system calls (read)
- It maintains state across function calls using a static variable
- It ensures that no data is lost between reads

The trade-off is performance: repeated string concatenation (strjoin) leads to multiple memory allocations and copies, resulting in O(n²) behavior in worst-case scenarios (e.g., very long lines). However, this is acceptable within the scope of the project.

---

## Notes

Common mistakes in this project include:

- Not handling NULL pointers correctly
- Memory leaks due to improper freeing
- Losing data between function calls
- Misunderstanding how read behaves with partial input

Understanding why the static buffer is necessary is key to mastering this project.

---

## Resources: Documentation & References

- Livro: *C Completo e Total*
- Bro Code YouTube Channel: https://www.youtube.com/watch?v=xND0t1pr3KY&t=22365s
- 42 subject PDF for get_next_line
- [Linux man pages](https://man7.org/linux/man-pages/)
- `man` pages for each reimplemented function (e.g., `man 3 malloc`)
- [Practicing — LeetCode](https://leetcode.com/)

---

## AI Usage

AI was used as a support tool for:

- Debugging memory management issues
- Understanding edge cases related to partial reads
- Improving code structure and reducing complexity
- Writing and refining documentation (README)

All core logic, implementation decisions, and final code adjustments were reviewed and validated manually.