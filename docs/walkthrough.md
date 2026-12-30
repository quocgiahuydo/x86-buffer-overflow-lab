# Technical walkthrough

This walkthrough explains the payload construction used in my completed CS 458/558 lab. The vulnerable C program and shellcode were supplied by the course.

Run the commands below from the repository root. Compilation requirements and the complete compiler command are in the [main README](../README.md).

## 1. Understand the vulnerable input

The target uses `gets()` to read input into a fixed-size buffer. This function does not receive the buffer's capacity, so an overlong input can write beyond the buffer.

In this lab, the overwrite reaches the saved return address. That address is stored in stack memory and tells the processor where to continue after the function returns.

The input overwrites the saved value in memory. A later return instruction uses that value as the next instruction address.

## 2. Reach the saved return address

My tested implementation uses 20 bytes of padding before the replacement address.

| Input byte positions | Purpose in the tested layout |
| --- | --- |
| 0–19 | Padding up to the saved return address. |
| 20–23 | Four bytes replacing the saved return address. |

The 20-byte offset describes the tested build. It should not be interpreted as the buffer's declared size: the distance can also include saved frame data and compiler padding.

## 3. Encode the address

The executable uses 32-bit x86 addresses, so the replacement address occupies four bytes. The bytes are written in little-endian order.

For the recorded target address `0x08049196`:

| Position in the address field | Byte |
| --- | --- |
| First byte | `96` |
| Second byte | `91` |
| Third byte | `04` |
| Fourth byte | `08` |

The generator writes binary bytes to the output file, rather than the printable text `08049196`.

## 4. Redirect execution to the success function

I used `nm` to find the address of `target()` in the compiled executable:

```bash
nm vuln_program | grep target
```

The address in my tested build was `08049196`. I generated and tested the first payload with:

```bash
python3 attack.py 08049196
./vuln_program < attack_string
```

This payload consists of 20 padding bytes followed by the four-byte function address. When the vulnerable function returns, execution continues at `target()`.

The recorded success message was:

```text
You have entered the correct passwd
```

## 5. Execute the supplied shellcode

The second mode builds a longer payload:

| Input byte positions | Content |
| --- | --- |
| 0–19 | Padding. |
| 20–23 | Guessed return address in little-endian order. |
| 24–279 | 256 NOP bytes, each `0x90`. |
| 280 onward | Instructor-provided shellcode. |

The return address must land inside the NOP sled. Execution then continues through the NOP instructions to the shellcode. This increases the range of possible landing addresses, but the chosen address must still be appropriate for that run.

My final working run used `ffffd9b0`:

```bash
python3 attack.py shellcode ffffd9b0
setarch "$(uname -m)" -R ./vuln_program < shell_string
```

The run opened a new shell. I used `exit` to return to the original shell.

## 6. Interpret the environment requirements

The assignment's compiler options disable stack-canary protection, request an executable stack, and build a non-PIE executable. These settings support the required demonstrations.

Disabling PIE does not disable stack ASLR. The `setarch` command disables ASLR for that process. Stack layouts can still differ when the environment, invocation path, or debugger context changes.

A segmentation fault indicates a failed run, but the cause could be an incorrect offset, incorrect byte order, an unsuitable address, or different build settings. The assignment suggested GDB for investigating failed runs.

## Recorded result

Both demonstrations worked in the original course testing environment. See the [results page](results.md) for the recorded values and the evidence to add.
