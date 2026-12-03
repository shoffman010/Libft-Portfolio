*This project has been created as part of the 42 curriculum by stehoffm.*

# Libft

## Description

A static C library that reimplements common libc functions and adds utilities
for strings, file descriptors, and singly linked lists.

This source-only portfolio snapshot keeps the original coursework repository
private because it also contains course material and unrelated exercises.

- **Libc-style functions:** character checks, string searches, byte-wise memory
  operations, allocation, and conversion.
- **Utilities:** split, trim, join, and slice strings; format integers; and write
  to file descriptors.
- **Linked lists:** create, traverse, update, and free `t_list` nodes.

## Instructions

Build `libft.a` with `make`. You need a C compiler, `make`, and `ar`.
Include `libft.h` in your C program and link against the archive:

```sh
make
cc -Wall -Wextra -Werror -I. example.c libft.a -o example
./example
```

Replace `example.c` with your own program. The default build includes the list
functions. Use `make clean` to remove object files, `make fclean` to also remove
the archive, or `make re` to rebuild from scratch.

## Resources

- System manual pages for libc behavior, including `man 3 memmove`.
- [CS50](https://cs50.harvard.edu/x/) for linked lists and
  [Makefile Tutorial](https://makefiletutorial.com/) for build rules.

I used small C tests and community Libft testers to check edge cases. I used
ChatGPT to study byte-wise memory operations and overlapping copies, and AI
assisted with a separate test harness and this README.
