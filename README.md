# CS 458/558 – Programming Assignment 2

Name: `Harry Do`  
B-Number: `B00994906`  
Language: Python 3

## Compile the vulnerable program

I compiled the provided program using the following command:

```bash
gcc -fno-stack-protector -z execstack -fno-pie -no-pie -m32 -O0 -g vuln_program.c -o vuln_program
```

## Part 1: Password bypass

First, I used `nm` to find the address of `target()`:

```bash
nm vuln_program | grep target
```

In the build I tested, the address was `08049196`. I passed this address to my program to generate `attack_string`:

```bash
python3 attack.py 08049196
```

Then, I tested the payload with:

```bash
./vuln_program < attack_string
```

The program printed the following message without me entering the correct password:

```text
You have entered the correct passwd
```

## Part 2: Shellcode exploitation

For this part, I used the `shellcode` argument followed by a guessed stack address:

```bash
python3 attack.py shellcode <guessed_addr>
```

For example:

```bash
python3 attack.py shellcode ffffd9b0
```

The address above is an example and needs to point inside the NOP sled for the current stack layout. This command generates a file named `shell_string`.

I tested the payload with ASLR disabled for this run:

```bash
setarch `uname -m` -R ./vuln_program < shell_string
```

When the payload worked, a new shell prompt appeared. I used `exit` to return to the original shell.

## How attack.py works

My program supports two modes based on the command-line arguments.

For the password bypass, it writes 20 bytes of padding followed by the 4-byte address of `target()` in little-endian order. In the build I tested, the padding reaches the saved return address. The next four bytes overwrite that address, so the program jumps to `target()` when the vulnerable function returns.

For the shellcode mode, the payload contains 20 bytes of padding, a 4-byte guessed return address in little-endian order, a 256-byte NOP sled, and the provided shellcode.

The guessed return address should point somewhere inside the NOP sled. The processor then executes the NOP instructions until it reaches the shellcode. This gives a larger range of addresses that can work, although the guessed address still needs to land inside the sled.

## Notes and results

The stack address depends on the environment where the program runs. Even with ASLR disabled, changes to environment variables or the path used to run the program can shift the stack layout. The addresses may also differ between GDB and a normal command-line run.

If the shellcode payload fails in another session or environment, I may need to check the stack layout again using GDB or a core dump and update the guessed address.

Both parts worked when I tested them using the commands listed above.

In my final tested run, the guessed address that successfully launched
a shell was `ffffd9b0`, determined from the stack layout at the time
of testing.
# x86-buffer-overflow-lab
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

## Attribution

This project was completed for CS 458/558 at Binghamton University. The vulnerable C program and shellcode were supplied as course materials. My work covers the Python generator, payload construction, testing, analysis, and documentation.
