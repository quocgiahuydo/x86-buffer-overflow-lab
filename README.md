# x86 Stack Buffer Overflow Lab

A 32-bit x86 Linux security lab demonstrating stack buffer overflows, return address overwrites, and execution of instructor-supplied shellcode using Python payloads.

**Author:** Harry Do  
**Course:** CS 458/558 — Introduction to Computer Security, Binghamton University  
**Language:** Python 3

## Overview

I completed this project as part of my computer security coursework. The goal was to understand how a buffer overflow in a C program can overwrite a saved return address and change where the program executes next.

I wrote a Python script that generates binary input files for two demonstrations:

1. Redirecting execution to the program's success function without entering the correct password.
2. Executing the shellcode supplied with the assignment to open a shell.

The vulnerable C program and shellcode were provided by the course.

## My contributions

- Implemented a Python generator with separate modes for the two demonstrations.
- Constructed the padding and encoded 32-bit addresses in little-endian order.
- Used `nm` to identify the success function's address.
- Combined a guessed return address, a NOP sled, and the supplied shellcode.
- Tested both demonstrations and documented the working results and environment limitations.

## Results

Both demonstrations worked in my course testing environment, as recorded in my completed assignment README.

| Demonstration | Recorded outcome |
| --- | --- |
| Password bypass | Printed `You have entered the correct passwd` without the correct password. |
| Supplied shellcode execution | Opened a new shell; `exit` returned to the original shell. |

The generator used a 20-byte offset to reach the saved return address in the tested build. The shellcode payload also included a 256-byte NOP sled.

## How the generator works

The script accepts command-line arguments, creates the payload, and writes it to a binary file.

| Mode | Payload layout | Output file |
| --- | --- | --- |
| Success-function address | 20 bytes of padding followed by the 4-byte target address. | `attack_string` |
| `shellcode` and a guessed address | 20 bytes of padding, a 4-byte return address, a 256-byte NOP sled, and the supplied shellcode. | `shell_string` |

Both addresses are stored in little-endian order. For example, the address `0x08049196` becomes the bytes `96 91 04 08`.

The overflow changes the saved return address in stack memory. When the vulnerable function returns, the processor uses that address to continue execution.

In shellcode mode, the guessed address must land inside the NOP sled. Execution then continues through the NOP instructions until it reaches the shellcode. The sled provides a range of possible landing addresses, but does not guarantee a successful run.

## Environment

The assignment was tested on a department Linux machine using a 32-bit x86 executable. Running it requires:

- Python 3.
- GCC with 32-bit compilation support.
- GNU binary utilities, including `nm`.
- `setarch` for the second demonstration.

The commands below assume that `attack.py` and the course-provided `vuln_program.c` are in the repository root.

## Build and run

### Compile the target

```bash
gcc -fno-stack-protector -z execstack -fno-pie -no-pie -m32 -O0 -g vuln_program.c -o vuln_program
```

These are the compilation settings required by the assignment.

| Option | Purpose |
| --- | --- |
| `-fno-stack-protector` | Disables compiler stack-canary protection. |
| `-z execstack` | Requests an executable stack. |
| `-fno-pie -no-pie` | Builds and links a non-PIE executable. |
| `-m32` | Builds for 32-bit x86. |
| `-O0` | Disables optimization. |
| `-g` | Includes debugging information. |

### Demonstration 1: password bypass

Find the address of `target()` in the compiled program:

```bash
nm vuln_program | grep target
```

In my tested build, the address was `08049196`. Using that value:

```bash
python3 attack.py 08049196
./vuln_program < attack_string
```

The recorded output was:

```text
You have entered the correct passwd
```

Use the address reported for your own compiled executable if it differs.

### Demonstration 2: supplied shellcode

The command format is:

```text
python3 attack.py shellcode <guessed_addr>
```

My final working run used the guessed stack address `ffffd9b0`:

```bash
python3 attack.py shellcode ffffd9b0
setarch "$(uname -m)" -R ./vuln_program < shell_string
```

This opened a new shell in my tested environment. Enter `exit` to return to the original shell.

## Environment limitations

The 20-byte offset and recorded addresses apply to the build I tested. Different builds or environments may change the layout.

Disabling PIE does not disable stack ASLR. The `setarch` command disables ASLR for that run. Environment variables, invocation paths, and running under GDB can still produce different stack layouts.

The results above describe my completed course tests. They are not a claim that the same addresses work on every machine.

## Security lessons

This project helped me understand stack frames, saved return addresses, little-endian encoding, and the connection between unsafe input handling and control flow.

The underlying issue is unbounded input into a fixed-size buffer. Correctly bounded input addresses that write, while stack canaries, non-executable memory, and address randomization provide additional defenses.

A patched target and comparisons between protection settings are possible extensions. They were not part of the completed assignment.

## Documentation

| Document | Contents |
| --- | --- |
| [Technical walkthrough](docs/walkthrough.md) | Stack layout, address encoding, and payload construction. |
| [Results](docs/results.md) | Recorded outcomes, tested values, and supporting evidence to add. |
| [Mitigations](docs/mitigations.md) | Relevant defenses and clearly labeled future work. |

## Attribution

This project was completed for CS 458/558 at Binghamton University. The vulnerable C program and shellcode were supplied as course materials. My work covers the Python generator, payload construction, testing, analysis, and documentation.
