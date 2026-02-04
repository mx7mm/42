# Mini Moulinette – Download & Run Guide

This guide explains how to download and run **Mini Moulinette** on a typical 42 setup. It’s written for beginners.

---

## 1) Prerequisites

- A working terminal
- Git installed
- Make (usually installed by default)

Check if Git is available:

```
git --version
```

---

## 2) Download (Clone) the Repository

Pick a folder where you want to store the tool, then run:

```
git clone https://github.com/liebecoder/mini-moulinette.git
```

This will create a folder named `mini-moulinette`.

---

## 3) Enter the Folder

```
cd mini-moulinette
```

---

## 4) Run the Tool

Most versions of Mini Moulinette can be run with:

```
./mini_moulinette.sh
```

If you get a permission error, make it executable:

```
chmod +x mini_moulinette.sh
```

Then run it again:

```
./mini_moulinette.sh
```

---

## 5) Typical Workflow

1. Open the tool
2. Select the Piscine project (C00, C01, etc.)
3. Let it run tests and check errors
4. Fix issues based on the output

---

## 6) Make a Permanent Alias (`mini`)

Add a shell alias so you can run Mini Moulinette with a short command.

### For zsh (most 42 setups)

1. Open your zsh config:

```
nano ~/.zshrc
```

2. Add this line (update the path if needed):

```
alias mini="/absolute/path/to/mini-moulinette/mini_moulinette.sh"
```

3. Reload your shell:

```
source ~/.zshrc
```

Now you can run:

```
mini
```

### For bash

Use the same alias line, but put it in:

```
~/.bashrc
```

Then reload:

```
source ~/.bashrc
```

---

## Troubleshooting

### “Command not found” or “Permission denied”

Use:
```
chmod +x mini_moulinette.sh
```

### “Git not found”

Install Git:
- On Ubuntu: `sudo apt install git`
- On macOS (42 Macs): already installed

### “No such file or directory”

Make sure you are inside the `mini-moulinette` folder:
```
cd mini-moulinette
```

---

## Notes

- Mini Moulinette is not the official 42 Moulinette
- Use it as a **local checker** only
- Always verify with the official evaluation
