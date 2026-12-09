*This project has been created as part of the 42 curriculum by mpirozzi.*

# Get Next Line

## Description

Get Next Line is a C function that reads a text line from a file descriptor.
Repeated calls return the following line until the end of the file is reached.
The returned line includes the final newline character when the source line
has one, and does not add one when it is not present.

This project introduces static variables and buffered I/O. The mandatory
implementation keeps unread data in a static pointer between calls. The bonus
implementation keeps separate state for every file descriptor.

## Instructions

Get Next Line has no Makefile. Compile the mandatory sources directly with:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -I.
```

The `BUFFER_SIZE` option is optional and may be omitted:

```bash
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c main.c -I.
```

To compile the bonus implementation:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c main.c -I.
```

Your `main.c` file is a test file and is not required in the 42 project.
For a test, you can use this example:

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("example.txt", O_RDONLY);
	if (fd < 0)
		return (1);
	line = get_next_line(fd);
	while (line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

## Algorithm

The implementation uses a static variable to retain unread bytes between calls.
On each call, it appends data read in blocks of `BUFFER_SIZE` bytes to the
saved line until a newline is found or `read` reaches the end of the descriptor.
It then:

1. Allocates and returns a copy containing only the first line, including its
   newline if one exists.
2. Removes that line from the saved data.
3. Keeps the remaining data in the static variable for the next call.
4. Frees the saved data and returns `NULL` when no bytes remain.

The mandatory implementation uses one static pointer. The bonus implementation
uses one static pointer per file descriptor, so calls to different descriptors
can be interleaved without mixing their remaining data.

The helper functions are responsible for length calculation, string joining,
newline search, memory allocation, and splitting the saved buffer.

## Resources

- [man 2 read](https://man7.org/linux/man-pages/man2/read.2.html) - read from a file descriptor
- [man 3 malloc and free](https://man7.org/linux/man-pages/man3/malloc.3.html) - malloc and free function for allocations
- [Static Variable](https://www.youtube.com/watch?v=OngGUoENgWo) - explanation of static variable
- [42 ft_get_next_line subject](#) - project requirements

### AI usage

AI was used only to clarify how the `OPEN_MAX` variable works for implementing it in bonus part.
