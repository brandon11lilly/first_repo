# READ THIS PART
*Right click the file on the left and click Open Preview to view easier*

Beau made this - chat summarized what I did into this file. If something doesn't make sense, open up the AI chat on the right side of the editor (VScode or Cursor) and ask the LLM what it is. 
- Not really important to understand all of this, what's important is forward momentum and building cool shit. Use AI to understand things. 
- Look at the other markdown file (summary2.md, and probably figma.md if summary2 is stupid) for ideas / stuff to do - including pulling and building features on my AI project - the repo will be linked in that file. 


# WSL Learning Environment Setup Summary

This file summarizes what we set up so far to create a **beginner-friendly coding environment** on your PC.

It’s written for someone who **doesn’t already know what WSL, Python, or Git are**. The goal of this setup is to give you a working place to learn. The technical terms in this summary are **things you’re expected to learn more about over time** (and you can use LLMs like ChatGPT to explain each concept as you go).

---

## What the “environment” is (in normal words)

To learn programming, you need a place where you can:

* Type commands and run code (a **terminal**)
* Install tools safely (without breaking your PC)
* Save your work in a project folder
* Optionally, connect your work to an online backup/version history (a **remote repo**)

This chat was focused on setting up that learning workspace.

---

## 1) WSL + Ubuntu were set up

### What WSL is

**WSL (Windows Subsystem for Linux)** lets your Windows computer run a Linux environment.

Why that matters:

* Many programming tutorials assume Linux-style commands
* Linux is a common environment used for real-world development
* It’s a safe “sandbox” for learning tools and coding

### What we did

* WSL was installed successfully.
* Windows features needed for WSL were enabled.
* The PC was restarted so the changes could fully apply.
* Ubuntu (a popular Linux version) was installed and launched.

Result:

* You can open Ubuntu and use Linux commands normally.

---

## 2) A Linux “workspace” folder was created

### Why this matters

Your code and projects should live somewhere consistent.

### What we did

Inside Ubuntu, a development folder was created:

```bash
~/dev
```

This is a simple, standard place to keep coding projects while you learn.

---

## 3) A Python project + virtual environment were created

### What Python is

**Python** is a beginner-friendly programming language used for:

* Learning to code
* Automation/scripts
* Web development
* Data analysis

### What a “virtual environment” is

A **virtual environment** is like a “sealed box” for a specific project’s Python packages.

Why that matters:

* Keeps project installs separate
* Prevents random conflicts with the computer’s main Python

### What we did

A project folder was created:

```bash
~/dev/myproj
```

A Python virtual environment was created and activated:

```bash
python3 -m venv venv
source venv/bin/activate
```

Result:

* Python work can be done inside that project safely.

---

## 4) Code editor integration did not work from the terminal

### What this was supposed to do

Many setups let you type a command like:

* `code .` (open VS Code in the current folder)
* `cursor .` (open Cursor in the current folder)

This is just a convenience feature for opening your project.

### What actually happened

* `cursor .` did **not** work in WSL.
* `code .` did **not** work in WSL.

Why:

* Cursor and VS Code are **Windows applications**.
* WSL is a **Linux environment**.
* The terminal commands that launch editors were not available / not configured.

Important:

* This does **not** mean WSL or Python is broken.
* It only means the “open editor from terminal” shortcut didn’t work.
* You can still learn and code without this part.

---

## 5) Your project was connected to an online GitHub repository

### What Git is

**Git** is a tool that tracks changes to your project files over time.

Think of it like:

* A timeline of “save points”
* The ability to undo mistakes
* A way to see what changed and when

### What a “remote repo” is

A **remote repository** (repo) is an online copy of a project.

Why that matters:

* Backup online
* Access from other computers
* Share with others

### What we did

You cloned your GitHub repository (an empty repo) into your WSL project area:

* Remote repo:

  ```
  https://github.com/brandon11lilly/first_repo
  ```
* Cloned into:

  ```
  ~/de
  ```
