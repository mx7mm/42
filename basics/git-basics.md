# Git Basics for Beginners

Git is a version control system that helps you track changes in your code and collaborate with others. This guide covers the essential commands you need for the 42 Piscine.

---

## What is Git?

Git is like a "save system" for your code. It:
- Keeps track of all changes you make
- Lets you go back to previous versions
- Allows multiple people to work on the same project

---

## Initial Setup (One Time Only)

Before using Git, configure your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

---

## Essential Git Commands

### 1. Clone a Repository

Download a repository from a server (like Vogsphere):

```bash
git clone <repository-url>
```

Example:
```bash
git clone git@vogsphere.42berlin.de:vogsphere/intra-uuid-12345678
```

### 2. Check Status

See which files have changed:

```bash
git status
```

This shows:
- **Untracked files**: New files Git doesn't know about
- **Modified files**: Files you changed
- **Staged files**: Files ready to be committed

### 3. Add Files (Stage Changes)

Tell Git which files to include in your next save:

```bash
# Add a single file
git add filename.c

# Add all files in current directory
git add .

# Add all files with a specific extension
git add *.c
```

### 4. Commit (Save Changes)

Save your changes with a message describing what you did:

```bash
git commit -m "Your message here"
```

Example:
```bash
git commit -m "Add ft_putchar function"
```

**Tips for good commit messages:**
- Be specific: "Fix loop in ft_strlen" is better than "Fixed bug"
- Use present tense: "Add feature" not "Added feature"

### 5. Push (Upload to Server)

Send your commits to the remote server:

```bash
git push
```

Or more specifically:
```bash
git push origin main
```

### 6. Pull (Download Updates)

Get the latest changes from the server:

```bash
git pull
```

---

## Common Workflow

Here's a typical workflow for submitting an exercise:

```bash
# 1. Navigate to your repository
cd your-repo-name

# 2. Check what files you've changed
git status

# 3. Add your files
git add ex00/ft_putchar.c

# 4. Commit with a message
git commit -m "Complete ex00 - ft_putchar"

# 5. Push to the server
git push
```

---

## Viewing History

### See All Commits
```bash
git log
```

### See a Shorter Version
```bash
git log --oneline
```

### See Changes in a File
```bash
git diff filename.c
```

---

## Fixing Mistakes

### Unstage a File (Undo git add)
```bash
git reset filename.c
```

### Discard Changes in a File
```bash
git checkout -- filename.c
```

**Warning**: This permanently discards your changes!

### Change the Last Commit Message
```bash
git commit --amend -m "New message"
```

---

## Important Tips for 42

1. **Always check before pushing**: Use `git status` to make sure you're only committing what you need
2. **Don't push compiled files**: Never push `.o` files or executables (use `.gitignore`)
3. **Commit often**: Make small, focused commits
4. **Push before evaluation**: Always push before your evaluation slot
5. **Check the right folder**: Make sure your files are in the correct `exXX/` directory

---
eine Lernstruktur für komplette Anfänger


## Common Errors and Solutions

### "Permission denied (publickey)"
Your SSH key is not set up. Generate one:
```bash
ssh-keygen -t ed25519
```
Then add the public key to your intra profile.

### "Everything up-to-date"
You forgot to commit before pushing:
```bash
git add .
git commit -m "Your message"
git push
```

### "error: failed to push some refs"
Pull first, then push:
```bash
git pull
git push
```

---

## Quick Reference Card

| Command | Description |
|---------|-------------|
| `git clone <url>` | Download a repository |
| `git status` | See changed files |
| `git add <file>` | Stage a file for commit |
| `git add .` | Stage all files |
| `git commit -m "msg"` | Save changes with message |
| `git push` | Upload to server |
| `git pull` | Download from server |
| `git log` | See commit history |
| `git diff` | See changes |
