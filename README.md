*This project has been created as part of the 42 curriculum by aayasrah.*

# libft

My own version of the basic C functions, written from scratch. It was my first project at 42, and I used it in most of the C projects after it.

## What is inside

34 functions, all starting with `ft_`:

| Group | Functions |
|---|---|
| Characters | `isalpha` `isdigit` `isalnum` `isascii` `isprint` `toupper` `tolower` |
| Strings | `strlen` `strlcpy` `strlcat` `strchr` `strrchr` `strncmp` `strnstr` `strdup` |
| Memory | `memset` `bzero` `memcpy` `memmove` `memchr` `memcmp` `calloc` |
| Numbers | `atoi` `itoa` |
| New strings | `substr` `strjoin` `strtrim` `split` `strmapi` `striteri` |
| Output | `putchar_fd` `putstr_fd` `putendl_fd` `putnbr_fd` |

## How to use it

```bash
make                              # builds libft.a
cc main.c -L. -lft -o program     # use it in a program
```

Add `#include "libft.h"` to your code. Other rules: `make clean`, `make fclean`, `make re`.
