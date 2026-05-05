# 42-ft_printf

![C](https://img.shields.io/badge/Language-C-blue)
![42](https://img.shields.io/badge/School-42_SP-black)
![Status](https://img.shields.io/badge/Status-Finished-brightgreen)

## 📌 About
ft_printf is a 42 project that consists of recoding the `printf()` function from the C standard library.
The goal is to understand variadic functions and practice string parsing in C.

## 🛠️ Supported Conversions

| Conversion | Description |
|---|---|
| `%c` | Prints a single character |
| `%s` | Prints a string |
| `%p` | Prints a pointer address in hexadecimal |
| `%d` | Prints a decimal integer |
| `%i` | Prints an integer in base 10 |
| `%u` | Prints an unsigned decimal integer |
| `%x` | Prints a number in lowercase hexadecimal |
| `%X` | Prints a number in uppercase hexadecimal |
| `%%` | Prints a literal percent sign |

## ▶️ Usage
Clone the repository and compile:
```bash
git clone https://github.com/Zephele/42-ft_printf.git
cd 42-ft_printf
make
```

Include in your project:
```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello, %s! Number: %d\n", "world", 42);
    return (0);
}
```

## 📚 What I learned
- How variadic functions work in C (`va_list`, `va_start`, `va_arg`, `va_end`)
- String parsing and format specifier handling
- Reusing code from previous projects (libft)
- Writing clean and modular C code

## Author
**Rafael Tanaka** — [GitHub](https://github.com/Zephele) · [LinkedIn](https://www.linkedin.com/in/rafael-tanaka-359232285/)
