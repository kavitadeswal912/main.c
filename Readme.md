| Command         | What it does                           | Example           |
| --------------- | -------------------------------------- | ----------------- |
| `pwd`           | Shows your current directory           | `pwd`             |
| `ls`            | Lists files and folders                | `ls`              |
| `ls -la`        | Lists all files, including hidden ones | `ls -la`          |
| `cd`            | Changes directory                      | `cd Documents`    |
| `cd ..`         | Goes up one folder                     | `cd ..`           |
| `cd ~`          | Goes to your home directory            | `cd ~`            |
| `mkdir`         | Creates a new folder                   | `mkdir Projects`  |
| `touch`         | Creates an empty file                  | `touch notes.txt` |
| `open .`        | Opens the current folder in Finder     | `open .`          |
| `open filename` | Opens a file with its default app      | `open notes.txt`  |
| `clear`         | Clears the terminal screen             | `clear`           |
| `history`       | Shows previously run commands          | `history`         |



Think of **Git as a time machine for your code**.

Without Git:

* You edit `string_1.c`.
* You accidentally delete half the code.
* It's difficult to get back to the previous working version.

With Git:

* You can save snapshots (called **commits**) of your project.
* You can go back to any previous snapshot.
* You can work on new features without affecting the main code.
* You can collaborate with other developers.

Let's learn Git from scratch.

---

# 1. `git init` — Start tracking a project

Suppose you have a folder:

```text
C Programs/
    string_1.c
```

Right now it's just a normal folder.

Run:

```bash
git init
```

Output:

```text
Initialized empty Git repository in ...
```

Git creates a hidden folder called:

```text
.git
```

This folder stores the entire history of your project.

Your project now looks like:

```text
C Programs/
    .git/
    string_1.c
```

**Think of `.git` as Git's brain.** Never delete it unless you want to remove Git from the project.

---

# 2. `git status` — Ask Git what's happening

This is probably the command you'll use most.

```bash
git status
```

Example output:

```text
On branch main

No commits yet

Untracked files:
    string_1.c
```

Git is saying:

> "I found `string_1.c`, but I'm not tracking it yet."

Imagine Git as a teacher taking attendance.

```
Teacher:
"I see a new student.
Should I add them to the register?"
```

---

# 3. `git add` — Tell Git what to save

Git does **not** automatically save every file.

You first tell Git:

```bash
git add string_1.c
```

or

```bash
git add .
```

The `.` means:

> Add everything in this folder.

Now run:

```bash
git status
```

Output:

```text
Changes to be committed:
    new file: string_1.c
```

This area is called the **Staging Area**.

Think of it like a shopping cart.

```
Files
     ↓
git add
     ↓
Shopping Cart (Staging Area)
     ↓
git commit
Receipt (Permanent Save)
```

---

# 4. `git commit` — Save a snapshot

Now permanently save everything you staged.

```bash
git commit -m "Added string program"
```

Output:

```text
1 file changed
```

Git creates your first snapshot.

Imagine saving a game.

```
Level 1
↓
Save Game

Continue playing...
```

Later:

```
Level 2
↓
Save Game

Continue...
```

Each save is a **commit**.

---

# 5. `git log` — View history

See all your saved versions.

```bash
git log
```

Example:

```text
commit 8af6d...

Author: Rahul

Added string program
```

A shorter version:

```bash
git log --oneline
```

Output:

```text
8af6d Added string program
```

Every commit has a unique ID.

---

# 6. `git diff` — See what changed

Suppose your code was:

```c
printf("Hello");
```

You change it to:

```c
printf("Hello World");
```

Run:

```bash
git diff
```

Git shows:

```text
-Hello
+Hello World
```

Meaning:

```
- removed

+ added
```

Very useful before committing.

---

# 7. `git restore` — Undo mistakes

Suppose you accidentally delete:

```c
printf("Hello");
```

Instead of panicking:

```bash
git restore string_1.c
```

Git restores the last committed version.

Like pressing **Undo**, but for the entire file.

---

# 8. `git branch` — Create another timeline

Imagine you're writing a book.

Main version:

```
Story
```

Now you want to try a different ending.

Instead of editing the original:

```
Story
   |
   +---- New Ending
```

That's a **branch**.

Create one:

```bash
git branch new-feature
```

Switch:

```bash
git switch new-feature
```

Now you can experiment freely.

---

# 9. `git merge`

Suppose your branch works perfectly.

Bring it back:

```bash
git merge new-feature
```

Now your main project includes those changes.

---

# 10. `git remote`

Your project is currently only on your laptop.

A **remote** is an online copy.

Usually GitHub.

Check:

```bash
git remote -v
```

Output:

```text
origin
```

`origin` means your GitHub repository.

---

# 11. `git push`

Upload your commits.

```
Laptop
   |
git push
   |
GitHub
```

Command:

```bash
git push
```

---

# 12. `git pull`

Download changes from GitHub.

```
GitHub
    |
git pull
    |
Laptop
```

Use this before starting work if other people are also making changes.

---

# Complete Example

Imagine you're creating your first C program.

### Step 1

```bash
git init
```

---

### Step 2

```bash
git status
```

Output:

```
string_1.c
```

---

### Step 3

```bash
git add string_1.c
```

---

### Step 4

```bash
git commit -m "Created first C program"
```

---

You edit the file.

```c
printf("Hello");
```

becomes

```c
printf("Hello World");
```

---

Run:

```bash
git status
```

Output:

```
modified: string_1.c
```

---

See the change:

```bash
git diff
```

---

Save it:

```bash
git add .
git commit -m "Updated greeting"
```

Now history looks like:

```
Commit 1
Created first C program

↓

Commit 2
Updated greeting
```

---

# The Three Areas in Git (The Most Important Concept)

Every beginner should understand this:

```
Working Directory
        |
        | git add
        ↓
Staging Area
        |
        | git commit
        ↓
Git Repository
```

### Working Directory

This is where you write your code.

```
string_1.c
```

You edit it normally.

---

### Staging Area

You tell Git:

> "I want to save these changes."

```bash
git add string_1.c
```

---

### Repository

Now permanently save it.

```bash
git commit -m "Fixed bug"
```

---

# Typical Daily Workflow

As you work on a project, you'll repeat this cycle over and over:

```text
Edit code
    ↓
git status
    ↓
git diff (optional, to review changes)
    ↓
git add .
    ↓
git commit -m "Describe what changed"
    ↓
git push (if using GitHub)
```

Once you understand this workflow, you'll be comfortable with most day-to-day Git usage.

---

## A note on Git vs. GitHub

Many beginners mix these up:

* **Git** is the version control software installed on your computer. It tracks changes locally.
* **GitHub** is a website that hosts Git repositories online so you can back them up, collaborate, and share your code.

You can use **Git without GitHub**, but GitHub relies on Git.

Once you're comfortable with the basics above, the next topics to learn are:

1. Creating and connecting a GitHub repository (`git remote add origin`).
2. Pushing your local repository to GitHub (`git push`).
3. Branching and pull requests for collaboration. These build naturally on the commands you've just learned.
