# get_next_line

A C function that reads a file descriptor **one line at a time**, using a static buffer between calls. Individual project at 42 School.

```c
int get_next_line(const int fd, char **line);
```

## Return value

| Value | Meaning |
|---|---|
| `1` | A line was read |
| `0` | End of file |
| `-1` | Error |

## Example

```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include "get_next_line.h"

int main(int ac, char **av)
{
    char *line = NULL;
    int  fd;

    if (ac != 2)
        return (1);
    fd = open(av[1], O_RDONLY);
    while (get_next_line(fd, &line) > 0)
    {
        printf("%s\n", line);
        free(line);
    }
    return (0);
}
```

```sh
git clone https://github.com/jsauron/get-next-line.git
cd get-next-line
make -C libft
gcc main.c get_next_line.c libft/libft.a -I libft
./a.out example.txt
```

## License

[MIT](LICENSE)

<p align="center"><a href="https://github.com/jsauron">Made with 🤍 by Jeanne Sauron</a></p>
