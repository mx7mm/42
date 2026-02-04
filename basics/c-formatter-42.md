# C Formatter 42 – Setup & Usage Guide

This guide explains how to install, configure, and use **C_formatter_42** to format your C code according to 42 norms.

---

## 1) Prerequisites

- Python 3 installed
- Git installed

Check Python:

```
python3 --version
```

---

## 2) Download (Clone) the Repository

```
git clone https://github.com/42School/C_formatter_42.git
```

This creates a folder named `C_formatter_42`.

---

## 3) Enter the Folder

```
cd C_formatter_42
```

---

## 4) Run the Formatter

To format a file:

```
python3 c_formatter_42.py path/to/your_file.c
```

Example:
```
python3 c_formatter_42.py C00/ex00/ft_putchar.c
```

---

## 5) Format an Entire Folder

```
python3 c_formatter_42.py path/to/folder/
```

Example:
```
python3 c_formatter_42.py C01/ex02/
```

---

## 6) Common Options

Depending on the version, these may be available:

- `-c` check only (no changes)
- `-i` modify files in place

Example:
```
python3 c_formatter_42.py -i C02/ex00/ft_strcpy.c
```

If your version does not support options, run without flags.

---

## Troubleshooting

### “Python not found”

Install Python 3:
- Ubuntu: `sudo apt install python3`
- macOS: already installed in 42 Macs

### “Permission denied”

Make sure you can access the file:
```
ls -l path/to/file.c
```

### “No such file or directory”

Double-check the file path and spelling.

---

## Notes

- Formatting helps readability and norm compliance
- Always run `norminette` after formatting
- Check your project rules for allowed tools
