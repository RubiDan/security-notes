# MyFirst.exe – patching a password check in x64dbg

- **Source:** Malware Analysis course
- **Tool:** x64dbg (64-bit)
- **Technique:** Binary patching / control-flow modification
- **Date:** 2026-11-30

## Goal
`MyFirst.exe` asks the user for a password. If the password is correct it prints `Congratulations!`, otherwise it prints nothing.

The goal is to change the program's logic so that a **wrong** password prints `Congratulations!`.

## What I did

### 1. Find the success string
I opened the program in x64dbg and searched for string references in the main module:
right-click → **Search for → Current Module → String references** (`Shift+D`).

![Searching string references](images/myfirst-01-string-references.png)

In the results I found `"Congratulations!"` and followed it to the code that uses it.

### 2. Find the jump condition
Just above the code that prints `Congratulations!` there is the password check:

```asm
00007FF782F64EB3  lea  rdx, qword ptr ds:[7FF782F6F058]   ; "123456"
...
00007FF782F64ECE  call myfirst.7FF782F6106E                ; compare input with the password
00007FF782F64ED3  test eax, eax
00007FF782F64ED5  jne  myfirst.7FF782F64F0A                ; skip the success message
00007FF782F64EDB  lea  rdx, qword ptr ds:[7FF782F6F060]   ; "Congratulations!"
```

The result of the compare function is tested with `test eax, eax`. If the result is not zero (the passwords don't match), `jne` jumps over the `Congratulations!` block to `7FF782F64F0A`.

![The jne that skips the success message](images/myfirst-02-jump-condition.png)

Side note: the expected password (`123456`) is stored as a plain string in the binary, so it is visible straight from the string references.

### 3. Flip the jump
I right-clicked the `jne` instruction → **Assemble** (`Space`) and changed it to `je` to the same address.

![Assemble menu](images/myfirst-03-assemble.png)

![Changing jne to je](images/myfirst-04-jne-to-je.png)

At the byte level this is a one-byte change, the short-jump opcode:

| Instruction | Opcode |
|---|---|
| `jne rel8` | `75 2F` |
| `je rel8`  | `74 2F` |

The **Patches** window (`Ctrl+P`) shows the change (`75 → 74`). From there, **Patch File** writes a patched copy of the executable to disk.

![Patches window](images/myfirst-05-patches.png)

## Result
With the patched binary, a wrong password (`123`) prints `Congratulations!`:

![Wrong password now succeeds](images/myfirst-06-wrong-password.png)

and the correct password (`123456`) prints nothing, because the logic is now inverted:

![Correct password now fails](images/myfirst-07-correct-password.png)

## Why it works
The whole check comes down to one conditional jump. Swapping `jne` for `je` flips the condition, so the program now takes the "success" path exactly when the comparison fails.

## Defensive takeaway
- A client-side check that ends in a single conditional jump can be bypassed by patching one byte.
- Hard-coded plaintext passwords are visible in a strings search, no debugging needed.
- Real software makes this harder with integrity checks, obfuscation, and moving the check server-side, but for anything running on the attacker's machine it's a delay, not a guarantee.

## What I learned
- How to navigate x64dbg: string references, following code from a string, the CPU view.
- How `test eax, eax` + `jne`/`je` implements an if/else in assembly.
- How to patch an instruction with Assemble and save the result with Patch File.
- That `jne` and `je` differ by one byte (`75` vs `74`).
