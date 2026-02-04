# Shell Commands for Beginners

The shell (terminal) is how you interact with your computer using text commands. This guide covers the essential commands you need for the 42 Piscine.

---

## Opening the Terminal

- On Linux: Press `Ctrl + Alt + T` or search for "Terminal"
- On macOS: Press `Cmd + Space` and type "Terminal"

---

## Navigation Commands

### Where Am I? (Print Working Directory)
```bash
pwd
```
Shows your current location in the file system.

### List Files
```bash
ls          # Basic list
ls -l       # Detailed list (permissions, size, date)
ls -a       # Show hidden files (starting with .)
ls -la      # Detailed list with hidden files
```

### Change Directory
```bash
cd folder_name     # Go into a folder
cd ..              # Go up one level (parent folder)
cd ~               # Go to home directory
cd /               # Go to root directory
cd -               # Go to previous directory
```

### Examples:
```bash
cd Documents       # Enter Documents folder
cd ex00            # Enter ex00 folder
cd ../ex01         # Go up one level, then into ex01
```

---

## File and Folder Operations

### Create a New Folder
```bash
mkdir folder_name         # Create one folder
mkdir -p ex00/test        # Create nested folders
```

### Create a New File
```bash
touch filename.c          # Create empty file
touch ex00/ft_putchar.c   # Create file in folder
```

### Copy Files
```bash
cp source destination     # Copy a file
cp file.c backup.c        # Example
cp -r folder1 folder2     # Copy a folder (recursive)
```

### Move or Rename Files
```bash
mv old_name new_name      # Rename a file
mv file.c ex00/           # Move file to folder
mv ex00/file.c ex01/      # Move file between folders
```

### Delete Files
```bash
rm filename               # Delete a file
rm -r folder_name         # Delete a folder and contents
rm -rf folder_name        # Force delete (be careful!)
```

**Warning**: `rm` permanently deletes files! There is no recycle bin.

---

## Viewing File Contents

### Display File Contents
```bash
cat filename.c            # Show entire file
```

### View Long Files Page by Page
```bash
less filename.c           # Navigate with arrows, quit with 'q'
more filename.c           # Similar to less
```

### View Beginning or End of File
```bash
head filename.c           # First 10 lines
head -20 filename.c       # First 20 lines
tail filename.c           # Last 10 lines
tail -20 filename.c       # Last 20 lines
```

---

## Text Editors in Terminal

### Nano (Beginner Friendly)
```bash
nano filename.c
```

**Nano Controls:**
- `Ctrl + O` → Save file
- `Ctrl + X` → Exit
- `Ctrl + K` → Cut line
- `Ctrl + U` → Paste line
- `Ctrl + W` → Search
- `Ctrl + G` → Help

### Vim (More Advanced)
```bash
vim filename.c
```

**Vim Basics:**
- Press `i` to enter insert mode (typing)
- Press `Esc` to exit insert mode
- Type `:w` then Enter to save
- Type `:q` then Enter to quit
- Type `:wq` then Enter to save and quit
- Type `:q!` then Enter to quit without saving

---

## Compiling C Programs

### Basic Compilation
```bash
cc filename.c             # Compile, creates a.out
./a.out                   # Run the program
```

### Compile with Custom Output Name
```bash
cc filename.c -o program_name
./program_name
```

### Compile with Warnings (Recommended)
```bash
cc -Wall -Wextra -Werror filename.c -o program
```

- `-Wall` → Enable all warnings
- `-Wextra` → Enable extra warnings
- `-Werror` → Treat warnings as errors

### Compile Multiple Files
```bash
cc file1.c file2.c -o program
```

---

## Useful Utilities

### Clear Screen
```bash
clear                     # Clear terminal
Ctrl + L                  # Shortcut to clear
```

### See Command History
```bash
history                   # Show all commands
!!                        # Repeat last command
!ls                       # Repeat last command starting with 'ls'
```

### Find Files
```bash
find . -name "*.c"        # Find all .c files
find . -name "ft_*"       # Find files starting with ft_
```

### Search Inside Files
```bash
grep "word" filename.c    # Find "word" in file
grep -r "word" .          # Search in all files
grep -n "word" file.c     # Show line numbers
```

### Count Lines, Words, Characters
```bash
wc filename.c             # Lines, words, characters
wc -l filename.c          # Only line count
```

---

## Permissions

### View Permissions
```bash
ls -l filename.c
```

Output example: `-rw-r--r--`
- First `-` = file type (- for file, d for directory)
- `rw-` = owner permissions (read, write)
- `r--` = group permissions (read)
- `r--` = others permissions (read)

### Change Permissions
```bash
chmod +x script.sh        # Make executable
chmod 755 script.sh       # rwx for owner, rx for others
chmod 644 file.c          # rw for owner, r for others
```

---

## Input/Output Redirection

### Redirect Output to File
```bash
echo "Hello" > file.txt   # Write to file (overwrites)
echo "World" >> file.txt  # Append to file
```

### Redirect Input from File
```bash
./program < input.txt     # Use file as input
```

### Pipe Output to Another Command
```bash
cat file.c | grep "int"   # Search for "int" in output
ls -l | wc -l             # Count files in directory
```

---

## Environment Variables

### View All Variables
```bash
env
```

### View Specific Variable
```bash
echo $HOME
echo $PATH
echo $USER
```

### Set a Variable
```bash
export MY_VAR="value"
```

---

## Quick Reference Card

| Command | Description |
|---------|-------------|
| `pwd` | Print current directory |
| `ls` | List files |
| `cd <dir>` | Change directory |
| `mkdir <dir>` | Create directory |
| `touch <file>` | Create empty file |
| `cp <src> <dst>` | Copy file |
| `mv <src> <dst>` | Move/rename file |
| `rm <file>` | Delete file |
| `cat <file>` | Display file contents |
| `nano <file>` | Edit file with nano |
| `vim <file>` | Edit file with vim |
| `cc file.c` | Compile C file |
| `./a.out` | Run compiled program |
| `clear` | Clear screen |
| `grep <word> <file>` | Search in file |
| `chmod +x <file>` | Make file executable |

---

## Tips for 42

1. **Use Tab for autocomplete**: Type first letters and press Tab
2. **Use Up Arrow**: Access previous commands
3. **Read error messages**: They tell you what went wrong
4. **Check file names**: Linux is case-sensitive (`File.c` ≠ `file.c`)
5. **Use man pages**: `man ls` shows the manual for `ls`
