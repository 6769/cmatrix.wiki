Welcome to the cmatrix wiki!


# Compile for win32

Locate ncurses, `#include <ncurses/ncurses.h>`.

Comment function `handle_sigwinch` and his caller lines.

Gcc:`gcc -DHAVE_CONFIG_H -I. -I/mingw64/include/ncurses `

USE Code::Blocks is better.
