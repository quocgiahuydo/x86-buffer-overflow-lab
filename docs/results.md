# Results

Both required demonstrations were completed successfully in my course testing environment. The outcomes below come from my completed assignment README.

## Recorded outcomes

| Demonstration | Generated file | Recorded outcome |
| --- | --- | --- |
| Redirect execution to the success function | `attack_string` | Printed `You have entered the correct passwd` without the correct password. |
| Execute the supplied shellcode | `shell_string` | Opened a new shell; `exit` returned to the original shell. |

## Values from the tested build

| Item | Recorded value |
| --- | --- |
| Target architecture | 32-bit x86 Linux executable. |
| Padding before the saved return address | 20 bytes. |
| Success-function address | `0x08049196`. |
| NOP sled length | 256 bytes. |
| Final working guessed stack address | `0xffffd9b0`. |
| ASLR setting for the shellcode test | Disabled for the target process using `setarch -R`. |

The addresses and offset describe the tested build and environment. They should not be treated as values that work on every machine.

## Evidence to add

This page currently summarizes the results from my assignment notes. Terminal screenshots and a raw transcript have not yet been added.

| Suggested image | What it should show |
| --- | --- |
| `assets/password-bypass.png` | The generation command, target execution, and success message. |
| `assets/shellcode-demo.png` | The test command, the new shell, and returning with `exit`. |
| `assets/stack-layout.png` | Optional original diagram explaining the offset and saved return address. |

Keep these images in the repository's root `assets/` folder. From this document, image paths begin with `../assets/`.

After adding the real screenshots, replace this evidence checklist with the images. For example:

```markdown
### Password-bypass result

![Password-bypass result](../assets/password-bypass.png)

### Shellcode result

![Shellcode demonstration result](../assets/shellcode-demo.png)
```

Use actual terminal captures, cropped to the relevant commands and results. Remove student IDs, private account details, and unrelated content.

## Reproducibility

These outcomes record the completed course tests. Preparing this documentation does not constitute a new run on the department machine.

If a later run uses a different environment or produces different addresses, record those details separately. Preserve the original values as observations from the original test.

Patched-target testing and comparisons between enabled protections remain possible extensions.

Return to the [main README](../README.md) or read the [technical walkthrough](walkthrough.md).
