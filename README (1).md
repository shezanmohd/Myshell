# MyShell — Custom Unix/Linux Shell

![Language](https://img.shields.io/badge/Language-C-A8B9CC?logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![POSIX](https://img.shields.io/badge/API-POSIX-2563EB)
![Domain](https://img.shields.io/badge/Domain-Systems%20Programming-7C3AED)

> A lightweight command-line shell built in C to explore how Unix-like operating systems manage processes, execute programs and coordinate inter-process communication.

## Overview

**MyShell** is an educational systems programming project that implements a custom command interpreter using Unix/POSIX interfaces. Rather than relying on an existing shell to execute commands, it creates child processes, loads executable programs, manages file descriptors and coordinates execution directly.

The project connects operating system theory with practical implementation, covering process lifecycle management, concurrent execution, pipes, I/O redirection and signal handling.

## Features

| Feature | Description | Example |
| --- | --- | --- |
| Command execution | Execute external programs with arguments | `ls -l` |
| Built-in commands | Navigate directories and exit the shell | `cd /tmp` |
| Sequential execution | Execute commands one after another | `pwd ## ls` |
| Parallel execution | Launch multiple child processes before waiting | `sleep 2 && sleep 3` |
| Output redirection | Write a simple command's output to a file | `ls > output.txt` |
| Command piping | Connect commands through pipes (experimental) | `ls \| wc -l` |
| Signal handling | Handle SIGINT and SIGTSTP at the shell level (partial) | `Ctrl+C`, `Ctrl+Z` |
| Dynamic prompt | Display the current working directory | `/home/user$` |

> **Custom syntax:** MyShell uses `&&` for parallel execution and `##` for sequential execution. These operators intentionally differ from conventional Bash semantics.

## System Architecture

```mermaid
flowchart TD
    A[User Input] --> B[Command Parser]
    B --> C{Execution Mode}
    C --> D[Single Command]
    C --> E[Sequential Execution]
    C --> F[Parallel Execution]
    C --> G[Pipeline]
    C --> H[Output Redirection]
    D --> I[Built-in or Child Process]
    E --> J[Process Management]
    F --> J
    G --> K[IPC and File Descriptors]
    H --> K
    I --> L[Execution Completion]
    J --> L
    K --> L
    L --> M[Return to Shell Prompt]
```

## Getting Started

### Prerequisites

- Linux or a compatible Unix-like environment (Windows users can use WSL)
- GCC compiler
- Git (optional, for cloning)

### Clone and compile

```bash
git clone https://github.com/shezanmohd/Myshell.git
cd Myshell
gcc -std=gnu11 -Wall -Wextra myshell.c -o myshell
```

### Run the shell

```bash
./myshell
```

### Example commands

```text
pwd
ls -l
cd /tmp
pwd ## ls
sleep 2 && sleep 3
ls > output.txt
ls | wc -l
exit
```

Examples are intended usage; the current pipeline and signal handling implementations have limitations described below. Use explicit directory paths with `cd` in the current version.

## Core Operating System Concepts

| Concept | Implementation |
| --- | --- |
| Process creation | `fork()` creates child processes |
| Program execution | `execvp()` replaces a child process image with an executable |
| Process synchronization | `wait()` and `waitpid()` collect child process status |
| Concurrent execution | Multiple child processes are launched before the parent waits |
| Inter-process communication | `pipe()` provides a channel between processes |
| File descriptor management | `dup2()` and `close()` manipulate process I/O |
| File operations | `open()`, `read()` and `write()` manage file and pipe I/O |
| Signal handling | `signal()` configures SIGINT and SIGTSTP handlers |
| Directory management | `chdir()` and `getcwd()` manage the working directory |

## Implementation Breakdown

| Function | Responsibility |
| --- | --- |
| `parseInput()` | Tokenizes command input using `strsep()` |
| `executeCommand()` | Handles `cd` and launches external programs |
| `executeSequentialCommands()` | Executes commands in order |
| `executeParallelCommands()` | Creates multiple child processes and waits for completion |
| `executeCommandRedirection()` | Redirects standard output to a file |
| `executePipedCommands()` | Parses pipeline stages and optional output destination |
| `pipe_execute()` | Connects processes using pipes and file descriptors |
| `handle_sigint()` / `handle_sigtstp()` | Handles terminal interrupt and suspend signals |
| `main()` | Runs the interactive read–parse–execute loop |

### Process execution lifecycle

```text
                  MyShell (Parent)
                         |
                       fork()
                    /         \
              Parent          Child
                |               |
              wait()          execvp()
                |               |
                |          Program runs
                |               |
                +------ Child exits
                |
         Return to prompt
```

### Inter-process communication

The intended pipeline design connects the standard output of one process to the standard input of the next through a kernel-managed pipe.

```text
 Command A          Kernel Pipe          Command B
  stdout  -------> [write | read] -------> stdin
```

`dup2()` maps the relevant pipe endpoints onto standard input or output. Unused descriptors should be closed to ensure correct EOF behavior and resource management.

## Technical Stack

- **Language:** C
- **Environment:** Linux / Unix-like systems
- **Interfaces:** POSIX process, signal and file I/O APIs
- **Compiler:** GCC
- **Core domains:** Operating Systems, Systems Programming, IPC, Concurrency

## Current Limitations & Future Scope

MyShell is an academic implementation, not a full Bash-compatible shell. The following improvements are planned:

- [ ] Launch all pipeline stages before waiting to prevent pipe-buffer deadlocks.
- [ ] Correct pipeline output redirection and close unused file descriptors.
- [ ] Support quoted arguments, repeated whitespace and input validation.
- [ ] Improve bounds checking, memory cleanup and error handling.
- [ ] Resolve the home directory dynamically instead of using a hardcoded path.
- [ ] Add input redirection (`<`) and append redirection (`>>`).
- [ ] Implement background execution and proper job control.
- [ ] Add automated tests for parsing and process execution.

## Learning Outcomes

- Understanding the relationship between a shell, user-space programs and the operating system kernel.
- Implementing process creation and execution using low-level interfaces.
- Exploring concurrency, synchronization and inter-process communication.
- Understanding standard streams, file descriptors and I/O redirection.
- Identifying resource management and reliability challenges in systems software.

## Author

**Mohd Shezan**  
B.Tech — Electronics and Communication Engineering, NIT Raipur  
[GitHub](https://github.com/shezanmohd)

---

*An exploration of the operating system mechanisms behind everyday command-line tools.*
