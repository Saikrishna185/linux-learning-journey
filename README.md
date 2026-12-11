# Linux Learning Journey

A hands-on learning repository documenting my journey from Linux
fundamentals to practical DevOps skills.

This repository stores my notes, terminal exercises, Bash scripts,
troubleshooting records, and small Linux projects.

## Learning Environment

  -----------------------------------------------------------------------
  Item                                Details
  ----------------------------------- -----------------------------------
  Operating system                    Ubuntu 24.04 LTS

  Hostname                            `NewUbuntu`

  Shell                               Bash

  Main workspace                      `~/lab`

  Learning approach                   Learn a concept, practise it in the
                                      terminal, and document the result
  -----------------------------------------------------------------------

System details such as the kernel version can change after updates.
Check current details with `uname -a` and `cat /etc/os-release`.

## Repository Structure

``` text
linux-learning-journey/
├── README.md
├── .gitignore
├── notes/
├── scripts/
├── backup/
└── labs/
    ├── block-01-filesystem/
    ├── block-02-permissions/
    └── ...
```

Folders will be added as each topic is studied.

## Learning Roadmap

  ------------------------------------------------------------------------
                            \# Topic                 Status
  ---------------------------- --------------------- ---------------------
                            01 Linux filesystem and  Practised; self-check
                               file operations       pending

                            02 File permissions and  Not started
                               ownership             

                            03 Users, groups, and    Not started
                               `sudo`                

                            04 Text processing:      Not started
                               `grep`, `cut`,        
                               `sort`, `uniq`,       
                               `awk`, `sed`          

                            05 Finding files:        Not started
                               `find`, `locate`,     
                               `which`, `whereis`    

                            06 Processes and         Not started
                               resource monitoring   

                            07 Networking            Not started
                               fundamentals and      
                               `curl`                

                            08 SSH and file transfer In progress

                            09 Vim and Bash          Not started
                               scripting             

                            10 Cron, systemd,        Not started
                               services, archives,   
                               and environment       
                               variables             

                            11 Linux troubleshooting Not started
                               and monitoring        

                            12 Linux health-check    Not started
                               capstone              
  ------------------------------------------------------------------------

## Block 01 --- Linux Filesystem and File Operations

### Concepts covered

-   Linux directory hierarchy and the root directory `/`
-   Important directories such as `/etc`, `/home`, `/var/log`, `/tmp`,
    `/usr`, and `/opt`
-   Navigating directories with `pwd` and `cd`
-   Listing files with `ls`, `ls -l`, `ls -a`, and `ls -la`
-   Creating files and directories with `touch` and `mkdir`
-   Creating nested directories with `mkdir -p`
-   Writing and appending text with `echo`, `>`, and `>>`
-   Copying, moving, and deleting files with `cp`, `mv`, and `rm`
-   Viewing file contents with `cat`, `head`, `tail`, and `less`
-   Terminal shortcuts and command history

### Commands reference

  Command               Purpose
  --------------------- ---------------------------------------------------------
  `pwd`                 Print the current working directory
  `ls`                  List directory contents
  `ls -la`              List all entries, including hidden ones, in long format
  `cd DIRECTORY`        Change directory
  `cd ~`                Go to the home directory
  `cd ..`               Move to the parent directory
  `cd -`                Return to the previous directory
  `touch FILE`          Create an empty file or update its timestamp
  `mkdir DIR`           Create a directory
  `mkdir -p a/b/c`      Create parent directories as needed
  `cp SOURCE DEST`      Copy a file
  `cp -r SOURCE DEST`   Copy a directory recursively
  `mv SOURCE DEST`      Move or rename a file or directory
  `rm FILE`             Remove a file
  `rm -i FILE`          Ask before removing a file
  `cat FILE`            Print a file's contents
  `head FILE`           Show the first lines of a file
  `tail FILE`           Show the last lines of a file
  `less FILE`           View a file page by page
  `history`             Show command history

### Redirection quick reference

  -----------------------------------------------------------------------
  Operator                            Meaning
  ----------------------------------- -----------------------------------
  `>`                                 Write standard output to a file,
                                      replacing its contents

  `>>`                                Append standard output to a file

  `2>`                                Redirect standard error

  `2>&1`                              Redirect standard error to the
                                      current standard-output destination

  `\|`                                Send one command's standard output
                                      to another command
  -----------------------------------------------------------------------

Be careful with `>` because it can overwrite existing file contents.

### Practice completed

The initial practice workspace was created under `~/lab`:

``` text
lab/
├── backup/
├── notes/
│   ├── day1.txt
│   └── day3.txt
└── scripts/
```

Practice included creating text files, testing overwrite and append
redirection, copying a file into `backup/`, moving a file, and safely
confirming file deletion with `rm -i`.

## Git and GitHub Workflow

This project is intended to be stored in the GitHub repository
`Saikrishna185/linux-learning-journey`.

``` bash
git status
git add .
git status
git commit -m "Describe the changes"
git push
```

The repository remote should use SSH. Check it with:

``` bash
git remote -v
```

Expected remote format:

``` text
git@github.com:Saikrishna185/linux-learning-journey.git
```

### SSH safety

-   The public key (`~/.ssh/id_ed25519.pub`) can be added to GitHub.
-   Never share, commit, or upload the private key
    (`~/.ssh/id_ed25519`).
-   Never commit passwords, access tokens, API keys, or other secrets.

## Practice Guidelines

1.  Understand what a command does before running it.
2.  Practise inside `~/lab` rather than changing system files.
3.  Use `man COMMAND` or `COMMAND --help` to read documentation.
4.  Inspect results with commands such as `pwd`, `ls`, `cat`, and
    `git status`.
5.  Be careful with destructive commands such as `rm`, `rm -r`, and
    `rm -rf`.
6.  Record useful commands, errors, causes, and fixes in the notes.
7.  Commit and push meaningful progress regularly.

## Session Notes Template

Use this template for each study session:

``` markdown
# Session: YYYY-MM-DD

## Topic
What I studied.

## Concepts learned
-

## Commands practised
```bash
# Add commands here
```

## \## What I understood

## Errors and fixes

-   Problem:
-   Cause:
-   Fix:

## \## Practice completed

## \## Questions to revisit

## \## Next session

\`\`\`

## Current Next Steps

-   Complete the Block 01 self-check.
-   Finish configuring and testing SSH authentication with GitHub.
-   Confirm that the local repository can push to the GitHub remote.
-   Begin Block 02: file permissions and ownership.

------------------------------------------------------------------------

**Goal:** Build Linux knowledge through consistent terminal practice and
document the work as a practical learning portfolio.
