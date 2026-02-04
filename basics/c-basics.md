# C Programming Basics for Beginners

This guide covers the fundamental concepts of C programming that you need for the 42 Piscine. It's designed for complete beginners with no prior coding experience.

---

## What is C?

C is a low-level programming language that gives you direct control over the computer's memory. It was created in 1972 and is still widely used today for operating systems, embedded systems, and performance-critical applications.

---

## Your First C Program

```c
#include <unistd.h>

int main(void)
{
    write(1, "Hello, World!\n", 14);
    return (0);
}
```

Let's break this down:

| Part | Explanation |
|------|-------------|
| `#include <unistd.h>` | Includes a library that gives us the `write` function |
| `int main(void)` | The starting point of every C program |
| `{ }` | Curly braces define blocks of code |
| `write(...)` | Prints text to the screen |
| `return (0);` | Tells the system the program finished successfully |

---

## Variables

Variables store data. In C, you must declare the type of data:

### Integer (Whole Numbers)
```c
int age;           // Declaration
age = 25;          // Assignment

int year = 2024;   // Declaration + Assignment
```

### Character (Single Letter)
```c
char letter;
letter = 'A';

char grade = 'B';
```

### String (Text)
```c
char *message = "Hello";
char name[] = "Alice";
```

---

## Data Types

| Type | Description | Example |
|------|-------------|---------|
| `int` | Whole numbers | `-5`, `0`, `42` |
| `char` | Single character | `'A'`, `'7'`, `'\n'` |
| `float` | Decimal numbers | `3.14`, `-0.5` |
| `double` | Precise decimals | `3.14159265` |
| `char *` | Text (string) | `"Hello"` |

---

## Operators

### Arithmetic Operators
```c
int a = 10;
int b = 3;

a + b    // 13 (addition)
a - b    // 7  (subtraction)
a * b    // 30 (multiplication)
a / b    // 3  (division - integer, no decimals)
a % b    // 1  (modulo - remainder of division)
```

### Comparison Operators
```c
a == b   // Equal to (false)
a != b   // Not equal to (true)
a > b    // Greater than (true)
a < b    // Less than (false)
a >= b   // Greater or equal (true)
a <= b   // Less or equal (false)
```

### Increment/Decrement
```c
a++;     // Same as: a = a + 1
a--;     // Same as: a = a - 1
```

---

## Conditions (if/else)

Execute code only if a condition is true:

```c
int age = 18;

if (age >= 18)
{
    // This runs if age is 18 or more
    write(1, "Adult\n", 6);
}
else
{
    // This runs if age is less than 18
    write(1, "Minor\n", 6);
}
```

### Multiple Conditions
```c
if (score >= 90)
    write(1, "A\n", 2);
else if (score >= 80)
    write(1, "B\n", 2);
else if (score >= 70)
    write(1, "C\n", 2);
else
    write(1, "F\n", 2);
```

---

## Loops

Repeat code multiple times.

### While Loop
```c
int i = 0;

while (i < 5)
{
    write(1, "Hello\n", 6);
    i++;
}
// Prints "Hello" 5 times
```

### For Loop
```c
int i;

for (i = 0; i < 5; i++)
{
    write(1, "Hello\n", 6);
}
// Same result: prints "Hello" 5 times
```

**Loop structure:** `for (start; condition; step)`
- **Start**: Runs once at the beginning
- **Condition**: Checked before each iteration
- **Step**: Runs after each iteration

---

## Functions

Functions are reusable blocks of code:

```c
// Function definition
int add(int a, int b)
{
    return (a + b);
}

// Using the function
int main(void)
{
    int result;
    result = add(5, 3);  // result is 8
    return (0);
}
```

### Function Parts
```c
int add(int a, int b)
│   │   └─── Parameters (input)
│   └─────── Function name
└─────────── Return type
```

### Void Functions (No Return Value)
```c
void say_hello(void)
{
    write(1, "Hello\n", 6);
}
```

---

## Arrays

Arrays store multiple values of the same type:

```c
// Array of 5 integers
int numbers[5] = {10, 20, 30, 40, 50};

// Accessing elements (index starts at 0!)
numbers[0]   // 10 (first element)
numbers[1]   // 20 (second element)
numbers[4]   // 50 (last element)
```

### Looping Through Arrays
```c
int numbers[5] = {10, 20, 30, 40, 50};
int i;

for (i = 0; i < 5; i++)
{
    // Process numbers[i]
}
```

---

## Strings (Character Arrays)

Strings are arrays of characters ending with `'\0'` (null character):

```c
char word[] = "Hello";
// Stored as: ['H', 'e', 'l', 'l', 'o', '\0']

// Accessing characters
word[0]   // 'H'
word[4]   // 'o'
word[5]   // '\0' (null terminator)
```

### String Length
```c
int i = 0;
while (word[i] != '\0')
{
    i++;
}
// i now contains the length
```

---

## Pointers (Important!)

A pointer stores the **memory address** of a variable.

### Understanding Memory
Every variable is stored somewhere in memory with an address:
```
Variable: age = 25
Address:  0x7fff5678
```

### Pointer Syntax
```c
int age = 25;       // Regular variable
int *ptr;           // Pointer declaration
ptr = &age;         // ptr now holds the address of age

// Two operators:
// &  = "address of" - gets the memory address
// *  = "value at"   - gets the value at an address
```

### Using Pointers
```c
int age = 25;
int *ptr = &age;

*ptr = 30;          // Changes age to 30!

// Why? Because *ptr means "the value at ptr's address"
// ptr points to age, so changing *ptr changes age
```

### Why Use Pointers?
1. **Modify variables in functions**:
```c
void set_to_42(int *n)
{
    *n = 42;        // Changes the original variable!
}

int main(void)
{
    int x = 0;
    set_to_42(&x);  // Pass the address
    // x is now 42
}
```

2. **Work with arrays and strings efficiently**

---

## The write() Function

At 42, you often use `write()` instead of `printf()`:

```c
#include <unistd.h>

write(1, "Hello", 5);
//    │   │       │
//    │   │       └── Number of bytes to write
//    │   └────────── What to write
//    └────────────── Where to write (1 = terminal)
```

### Printing a Single Character
```c
void ft_putchar(char c)
{
    write(1, &c, 1);
}
```

### Printing a String
```c
void ft_putstr(char *str)
{
    int i = 0;
    while (str[i] != '\0')
    {
        write(1, &str[i], 1);
        i++;
    }
}
```

---

## Common Mistakes to Avoid

### 1. Forgetting Semicolons
```c
int x = 5    // WRONG: Missing semicolon
int x = 5;   // Correct
```

### 2. Using = Instead of ==
```c
if (x = 5)   // WRONG: This assigns 5 to x
if (x == 5)  // Correct: This compares x to 5
```

### 3. Array Out of Bounds
```c
int arr[3] = {1, 2, 3};
arr[3] = 4;  // WRONG: Index 3 doesn't exist!
             // Valid indices are 0, 1, 2
```

### 4. Forgetting String Null Terminator
```c
char str[5] = "Hello";  // WRONG: No space for '\0'
char str[6] = "Hello";  // Correct: 5 letters + '\0'
```

### 5. Uninitialized Variables
```c
int x;
x = x + 1;   // WRONG: x has garbage value
int x = 0;
x = x + 1;   // Correct: x starts at 0
```

---

## 42 Norm Rules (Summary)

At 42, your code must follow specific rules:

1. **Max 25 lines per function**
2. **Max 80 characters per line**
3. **Max 4 parameters per function**
4. **Max 5 variables per function**
5. **No inline comments (// or /* */ inside functions)**
6. **Only allowed functions specified in the subject**
7. **Use tabs for indentation**
8. **Spaces around operators**

---

## Quick Reference

### Printing Characters
```c
write(1, &c, 1);           // Print single char
```

### Looping Through Characters
```c
char c = 'a';
while (c <= 'z')
{
    write(1, &c, 1);
    c++;
}
```

### Check if Character is...
```c
// Lowercase letter
if (c >= 'a' && c <= 'z')

// Uppercase letter
if (c >= 'A' && c <= 'Z')

// Digit
if (c >= '0' && c <= '9')
```

### ASCII Conversions
```c
c - 32       // lowercase to uppercase ('a' → 'A')
c + 32       // uppercase to lowercase ('A' → 'a')
c - '0'      // digit char to number ('5' → 5)
n + '0'      // number to digit char (5 → '5')
```
