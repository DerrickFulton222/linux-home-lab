# Week 1 - Linux Fundamentals

## Goal

Learn the basics of navigating and managing files and directories in Linux using Ubuntu.

## Environment

- Ubuntu Linux
- Oracle VirtualBox
- Bash Terminal

## Commands I Practiced

### pwd
Shows my current working directory.

### ls
Lists files and directories in my current location.

### cd
Changes my current directory.

### mkdir
Creates a new directory.

### touch
Creates an empty file.

### cat
Displays the contents of a file.

### echo
Outputs text. I used it to write text into a file.

### cp
Copies a file from a source to a destination.

Example:

`cp notes.txt backups/`

I learned that `notes.txt` is the source and `backups/` is the destination.

### mv
Moves a file to another location or renames a file.

Example:

`mv practice.txt logs/`

I also used `mv` to rename a file:

`mv commands.txt linux-commands.txt`

### rm
Removes a file. Unlike moving a file, rm deletes it, so I should verify the filename and my current directory before using it.

I practiced safely by creating a temporary file:

`touch delete-me.txt`

Then removing it:

`rm delete-me.txt`

## My Troubleshooting Process

When I receive an error such as "No such file or directory":

1. Run `pwd` to check my current location.
2. Run `ls` to see the files and directories around me.
3. Check the spelling of the filename.
4. Check whether I am using the correct path.
5. Read the error message before trying another command
---

### Problem 2 - No Such File or Directory

I tried using `cat notes.txt` while I was in the wrong directory.

**What I learned:** Linux commands operate based on my current location unless I provide another path.

---

### Problem 3 - Incorrect Filename

I tried:

`cp notes.text backups/`

Linux returned:

`cp: cannot stat 'notes.text': No such file or directory`

The actual filename was `notes.txt`.

**Fix:** I checked the filename and ran:

`cp notes.txt backups/`

**What I learned:** Linux requires accurate filenames and paths.

## What I Learned

Today I learned how to:

- Navigate the Linux filesystem
- Identify my current directory
- List files and directories
- Create files and directories
- Read file contents
- Copy files
- Move files
- Rename files
- Delete files
- Troubleshoot basic Linux errors

### Week 1 Reflection
The biggest lesson I learned today is that Linux commands depend on my current location and the paths I provide.

I also learned that small mistakes matter. For example, `notes.text` and `notes.txt` are different filenames.

Instead of guessing when a command fails, I can use commands such as `pwd` and `ls` to investigate the problem.

## Week 1 Status
Completed Linux filesystem and file-management fundamentals.

