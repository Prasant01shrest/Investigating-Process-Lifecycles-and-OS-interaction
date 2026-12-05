# Investigating-Process-Lifecycles-and-OS-interaction

This repository contains practical laboratory exercises completed as part of the Operating Systems coursework. The labs explore how C programs interact with the Linux operating system, including process management, process identification, standard I/O, exit codes, C libraries, linking, and ELF executable inspection.

## Repository Structure

```text
.
├── Lab 2.1/
│   ├── output/
│   │   └── procinfo
│   └── procinfo.c
│
├── Lab 2/
│   ├── Output/
│   ├── alive.c
│   ├── control.c
│   ├── exit.c
│   ├── identity.c
│   ├── input.c
│   └── README.md
│
└── README.md
```

## Lab 2.1: C Libraries, Linking, and ELF Executable Structure

### Objective

To understand how C programs use the Standard Library, how libraries are linked during compilation, and how Linux executable files are structured.

### Topics Covered

- **C Standard Library (libc):** Understanding the role of C libraries and their functions.
- **Header Files:** Exploring `.h` files and their locations in `/usr/include/`.
- **Static and Shared Libraries:** Understanding `.a` and `.so` library files.
- **Static Linking:** Embedding required library code into an executable.
- **Dynamic Linking:** Loading shared libraries at runtime.
- **ELF Structure:** Understanding the Executable and Linkable Format.
- **Executable Inspection:** Using `readelf` and `ldd` to inspect executable files and their dependencies.

### Source File

| File | Description |
|---|---|
| `procinfo.c` | Displays process information, including PID, PPID, current time, and executable path. |

### Compilation and Execution

Navigate to the Lab 2.1 directory:

```bash
cd "Lab 2.1"
```

Compile the program:

```bash
gcc procinfo.c -o output/procinfo
```

Run the executable:

```bash
./output/procinfo
```

### Important Commands

```bash
# Create a statically linked executable
gcc -static procinfo.c -o output/procinfo_static

# Inspect ELF header
readelf -h output/procinfo

# Inspect program headers
readelf -l output/procinfo

# Inspect dynamic section
readelf -d output/procinfo

# Check shared library dependencies
ldd output/procinfo
```

---

## Lab 2: Investigating Process Lifecycles and OS Interaction

### Objective

To explore how C programs interact with the Linux kernel and how the operating system manages processes, execution, input/output, and program termination.

### Tasks and Source Files

| Source File | Description |
|---|---|
| `alive.c` | Creates a long-running process using a loop and `sleep()` to demonstrate process monitoring. |
| `identity.c` | Retrieves and displays the Process ID (PID) and Parent Process ID (PPID) using `getpid()` and `getppid()`. |
| `exit.c` | Demonstrates successful and unsuccessful program termination using return codes. |
| `input.c` | Demonstrates standard input and output using `scanf()` and `printf()`. |
| `control.c` | Demonstrates conditional execution and process termination based on user input. |

### Compilation and Execution

Navigate to the Lab 2 directory:

```bash
cd "Lab 2"
```

Compile and execute each program individually:

**1. Process Monitoring**

```bash
gcc alive.c -o Output/alive
./Output/alive &
```

Monitor the running process:

```bash
ps aux | grep alive
```

**2. Process Identification**

```bash
gcc identity.c -o Output/identity
./Output/identity &
```

Verify the process information:

```bash
ps -p <PID> -o pid,ppid,cmd
```

**3. Exit Codes**

```bash
gcc exit.c -o Output/exit
./Output/exit
echo $?
```

The program returns `0` for success and `1` for failure.

**4. Standard Input and Output**

```bash
gcc input.c -o Output/input
./Output/input
```

**5. Conditional Execution and Termination**

```bash
gcc control.c -o Output/control
./Output/control
echo $?
```

### Key Concepts Learned

- Process lifecycle and process monitoring.
- PID and PPID identification.
- Background process execution using `&`.
- Linux process inspection using `ps`.
- Program termination and exit status.
- Standard input (`stdin`) and standard output (`stdout`).
- Conditional execution using `if-else`.
- Interaction between C programs and the Linux kernel.

---

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| C Programming Language | Writing and implementing the lab programs. |
| GCC | Compiling C source code into executable files. |
| Linux | Environment for compiling and executing programs. |
| Terminal | Running commands and interacting with programs. |
| `readelf` | Inspecting ELF executable structures. |
| `ldd` | Examining shared library dependencies. |
| `ps` | Monitoring and inspecting running processes. |
| Git and GitHub | Version control and repository management. |

## Learning Outcomes

After completing these laboratory exercises, the following concepts were explored:

1. Understanding how C programs use standard libraries and external functions.
2. Identifying the differences between static and dynamic linking.
3. Understanding the structure of ELF executables and their dependencies.
4. Inspecting executable metadata using Linux command-line utilities.
5. Understanding how Linux identifies and manages processes.
6. Demonstrating process execution, monitoring, and termination.
7. Understanding how C programs communicate with the operating system through standard I/O and process-related functions.

## Author

**Student Project – Operating Systems Laboratory**

This repository contains the source code and compiled outputs of the practical exercises.
