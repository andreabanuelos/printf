# ft_printf

![42](https://img.shields.io/badge/42-Urduliz-000000)
![C](https://img.shields.io/badge/C-99-A8B9CC)

A re-implementation of the C `printf` function, built as a static library
(`libftprintf.a`). The project is about **variadic functions** (`va_list`,
`va_start`, `va_arg`) and converting numbers to text in different bases.

## Supported conversions

| Conversion | Prints |
| --- | --- |
| `%c` | a character |
| `%s` | a string (`(null)` for `NULL`) |
| `%p` | a pointer address in hexadecimal (`(nil)` for `NULL`) |
| `%d` `%i` | a signed decimal integer |
| `%u` | an unsigned decimal integer |
| `%x` `%X` | a number in lowercase / uppercase hexadecimal |
| `%%` | a percent sign |

Like the original, it returns the number of characters printed.
Output and return values match the system `printf` for all these conversions,
including `INT_MIN`, `UINT_MAX` and `NULL` pointers.

## Usage

```bash
make    # builds libftprintf.a
```

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("%s has %d projects (%x in hex)\n", "Andrea", 42, 42);
}
```

```bash
cc main.c -L. -lftprintf -o main
```

Compiled with `-Wall -Wextra -Werror` and written following the 42 Norm.
