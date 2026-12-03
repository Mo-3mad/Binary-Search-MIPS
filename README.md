<div align="center">

# Binary Search in MIPS Assembly

**Iterative binary search procedure in MIPS32 Assembly for the MARS simulator, featuring MIPS calling-convention register preservation (`$sp` stack frames), `$a0–$a3` argument passing, and console syscall I/O.**

[![MIPS](https://img.shields.io/badge/Assembly-MIPS32%20(MARS)-00599C?style=for-the-badge)](Binary%20Search.asm.txt)
[![Architecture](https://img.shields.io/badge/Algorithm-Binary%20Search%20O(log%20n)-10b981?style=for-the-badge)](Binary%20Search.asm.txt)

[View Assembly Source (`Binary Search.asm.txt`)](Binary%20Search.asm.txt)

</div>

---

## Overview

[`Binary Search.asm.txt`](Binary%20Search.asm.txt) implements an interactive iterative `Binsearch` subroutine targeting a pre-loaded sorted 10-element 32-bit integer array (`arr = [2, 4, 5, 6, 8, 10, 12, 14, 16, 19]`). The caller prompts for an integer key via MARS syscalls, invokes `jal Binsearch`, and prints either the 0-based matching index (`0–9`) or a not-found message.

### Calling Convention & Stack Frame (`28 Bytes`)

| Register / Slot | Role in `Binsearch` |
|---|---|
| **`$a0` / `4($sp)`** | Base address of sorted word array `arr` (`0x10010000...`) |
| **`$a1` / `8($sp)`** | Lower search bound `l` (initialized to `0`) |
| **`$a2` / `12($sp)`** | Upper search bound `h` (initialized to `9`) |
| **`$a3` / `16($sp)`** | Target search key |
| **`$ra` / `0($sp)`** | Preserved return address |
| **`$s0, $s1` / `20..24($sp)`** | Preserved saved registers (`arr[mid]` and midpoint index `mid`) |
| **`$v0`** | Return value: 0-based index (`0..9`) on match, or `-1` if absent |

---

## Execution Flow

```mermaid
flowchart TD
  Start["main: Prompt via syscall 4<br/>Read integer key (syscall 5 -> $s0)"] --> Call["Setup $a0=&arr, $a1=0, $a2=9, $a3=key<br/>jal Binsearch"]
  Call --> Frame["Allocate 28B Stack Frame ($sp)<br/>Save $ra, $a0..$a3, $s0..$s1"]
  Frame --> Loop{"l <= h (sle)?"}
  Loop -->|No| NotFound["Return $v0 = -1"]
  Loop -->|Yes| Mid["mid = (l + h) / 2<br/>Load arr[mid] via (mid * 4)"]
  Mid --> Cmp{"arr[mid] == key?"}
  Cmp -->|Yes| Found["Return $v0 = mid"]
  Cmp -->|No| Branch["If key < arr[mid]: h = mid - 1<br/>Else: l = mid + 1"] --> Loop
  Found --> Restore["Restore 7 registers + 28B stack<br/>Print index (syscall 1) & Exit (10)"]
  NotFound --> Restore
```

---

## Repository Structure

```text
Binary-Search-MIPS/
├── Binary Search.asm.txt    # MIPS32 source code (MARS assembler + pseudo-instructions)
└── README.md
```

---

## Running in MARS

1. Open **MARS** (MIPS Assembler and Runtime Simulator).
2. Enable pseudo-instructions (`Settings -> Permit extended (pseudo) instructions and formats` — default in MARS) since the source uses `sle`, 3-operand `div`/`mul`, `move`, `li`, and `la`.
3. Load [`Binary Search.asm.txt`](Binary%20Search.asm.txt) (or rename/save as `.asm` in MARS `File -> Open` with *All Files* filter).
4. Assemble (**F3**) and Run (**F5**), then enter a test value (e.g., `12` → returns index `6`, or `7` → prints `Sorry, it's not in the array.`).

---

## Author

**Mohamed Emad Fawzy**  
GitHub: [@Mo-3mad](https://github.com/Mo-3mad) · LinkedIn: [moo-emad](https://linkedin.com/in/moo-emad)
