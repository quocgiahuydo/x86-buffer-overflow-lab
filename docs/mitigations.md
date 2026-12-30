# Mitigations and security lessons

The original assignment demonstrated the overflow with specific protections disabled. This document explains defenses relevant to that behavior.

The defenses below are a technical discussion. I have not implemented a patched target or completed protection-comparison experiments as part of the original project.

## Address the unsafe input

The underlying issue is unbounded input into a fixed-size buffer. `gets()` cannot limit the write because it does not receive the destination buffer's capacity.

A corrected implementation should use bounded input, supply the actual buffer capacity, and handle truncated input appropriately. The password check should then operate on input that was read without corrupting adjacent memory.

## Understand the additional protections

| Protection | Expected effect relevant to this lab | Limitation |
| --- | --- | --- |
| Stack canaries | Can detect some stack overwrites before the function returns. | Do not correct the unsafe input operation. |
| Non-executable stack | Prevents execution of injected code stored on the stack, as used in the second demonstration. | Does not by itself prevent redirecting execution to existing executable code. |
| PIE with ASLR | Makes executable-code addresses less predictable across runs. | Does not repair the memory corruption. |
| Stack ASLR | Makes stack addresses less predictable across runs. | Does not guarantee memory safety. |
| Correctly bounded input | Prevents this input operation from writing beyond its destination buffer. | Requires correct capacity and input-handling logic. |

## Connect the defenses to the original configuration

| Original setting | Role in the demonstration |
| --- | --- |
| `-fno-stack-protector` | Disables compiler stack-canary protection. |
| `-z execstack` | Requests an executable stack for the supplied shellcode. |
| `-fno-pie -no-pie` | Builds a non-PIE executable. |
| `setarch -R` | Disables ASLR for the target process in the shellcode test. |

Disabling PIE and disabling ASLR are separate settings. A non-PIE executable can still run with randomized stack addresses.

## Possible next experiments

These are future work:

1. Create a separate patched version using bounded input.
2. Check that normal and overlong inputs are handled correctly.
3. Compare the original program with builds that enable individual protections.
4. Record the actual behavior of each configuration, including successful runs, detected corruption, or blocked execution.

A protection flag in a compilation command is not itself a runtime test result. Any future comparison should include the exact configuration and observed outcome.

Return to the [main README](../README.md).
