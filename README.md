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
