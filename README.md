# Blood Bank Allocation Controller (CPU Sim)

A custom 16-bit CPU architecture and assembly-level inventory management system designed in **CPU Sim**. This project automates blood bank stock tracking, donor-patient compatibility matching, stock replenishment, and persistent file I/O using a custom Instruction Set Architecture (ISA).

---

##   Table of Contents
- [Project Overview](#-project-overview)
- [System Architecture](#-system-architecture)
  - [Hardware Specifications](#hardware-specifications)
  - [Registers](#registers)
  - [Memory-Mapped I/O & Constants](#memory-mapped-io--constants)
- [Instruction Set Architecture (ISA)](#-instruction-set-architecture-isa)
- [Application Logic & Workflow](#-application-logic--workflow)
  - [Blood Type Encoding](#blood-type-encoding)
  - [Command Codes](#command-codes)
  - [Allocation Algorithm](#allocation-algorithm)
- [File Structure & Setup](#-file-structure--setup)
- [Usage Example](#-usage-example)

---

##   Project Overview

The **Blood Bank Allocation Controller** simulates an embedded medical inventory controller. Upon startup, it reads existing blood unit quantities from an external storage file (`stock.txt`), processes real-time patient requests or restock operations via console input, evaluates donor compatibility using a dedicated hardware instruction (`compat`), and writes updated inventory levels back to disk upon termination.

### Key Features
* **Custom 16-Bit CPU (`cpu_processor_final.cpu`):** Built from scratch with 35+ machine instructions, stack operations, conditional branching, and hardware-level blood compatibility checking.
* **Best-Fit Donor Selection:** Automatically scans all 8 blood types, filters for compatible donors, and allocates a unit from the compatible blood type with the **highest available stock** to prevent premature depletion of rare types.
* **Persistent Storage:** Reads initial stock levels from `stock.txt` and saves updated counts upon exit.
* **Input Validation & Alerts:** Detects invalid blood/command codes (`-2` / `ERROR`) and triggers shortage alarms (`1` / `NOBLOOD`) when no compatible units are available.

---

##   System Architecture

### Hardware Specifications
* **Word Size:** 16-bit
* **Main Memory (RAM):** 4096 bytes (`cellSize = 8` bits, 2 bytes per 16-bit word)
* **Instruction Format:** 16-bit fixed width (`6-bit` Opcode + `10-bit` Address/Unused field)
* **Address Space:** 10-bit direct addressing (`0` to `1023` via address mask `msk = 1023`)

### Registers
| Register | Width | Initial Value | Purpose |
| :--- | :--- | :--- | :--- |
| `acc` | 16-bit | `0` | Primary Accumulator for arithmetic, logic, and I/O |
| `pc` | 16-bit | `0` | Program Counter (increments by 2 per instruction fetch) |
| `ir` | 16-bit | `0` | Instruction Register |
| `mar` | 16-bit | `0` | Memory Address Register |
| `mdr` | 16-bit | `0` | Memory Data Register |
| `sp` | 16-bit | `4094` | Stack Pointer (grows downward by 2 bytes) |
| `r1`, `r2`, `r3` | 16-bit | `0` | General-purpose / Index registers (`r1`: table pointer, `r2`: patient code, `r3`: donor loop index) |
| `tmp` | 16-bit | `0` | Temporary ALU scratchpad register |
| `msk` | 16-bit | `1023` (`0x03FF`) | Bitmask used to isolate the 10-bit address field from `ir` |
| `zf`, `sf`, `cf` | 1-bit | `0` | Condition Flags: Zero (`zf`), Sign (`sf`), Carry (`cf`) |
| `status` | 3-bit | `0` | Processor status register (Bit 0 acts as the `halt` condition bit) |

### Memory-Mapped I/O & Constants
The CPU defines four global `EQU` memory-mapped ports for hardware signaling:
* **`PATIENT` (`1008`):** Receives/latches the incoming patient blood type code.
* **`ALLOC` (`1010`):** Outputs the allocated donor blood type code.
* **`ALARM` (`1012`):** Outputs `0` on successful allocation or `1` on blood shortage.
* **`REMAIN` (`1014`):** Outputs the remaining unit count of the allocated blood type.

---

##  Instruction Set Architecture (ISA)

| Opcode | Mnemonic | Format | Description |
| :--- | :--- | :--- | :--- |
| `0` | `stop` | `op` | Sets the `halt` bit and terminates execution. |
| `1` | `load` | `op addr` | Loads 16-bit value from `RAM[addr]` into `acc`. |
| `2` | `store` | `op addr` | Stores `acc` into `RAM[addr]`. |
| `3` | `read` | `op` | Reads an integer from the console into `acc`. |
| `4` | `write` | `op` | Writes `acc` as an integer to the console. |
| `5` | `add` | `op addr` | `acc = acc + RAM[addr]` |
| `6` | `subtract`| `op addr` | `acc = acc - RAM[addr]` |
| `7` | `jump` | `op addr` | Unconditional jump (`pc = addr`). |
| `8` | `jumpz` | `op addr` | Jump to `addr` if `acc == 0`. |
| `9` | `jumpn` | `op addr` | Jump to `addr` if `acc < 0`. |
| `10` | `in` | `op addr` | Reads data from memory-mapped port `addr` into `acc`. |
| `11` | `out` | `op addr` | Writes `acc` to memory-mapped port `addr`. |
| `12` | `loadx` | `op` | Indirect load: `acc = RAM[r1]`. |
| `13` | `storex` | `op` | Indirect store: `RAM[r1] = acc`. |
| `14` | `loadi` | `op addr` | Double-indirect load: `acc = RAM[RAM[addr]]`. |
| `15–20` | `tor1..3` / `fromr1..3` | `op` | Transfers data between `acc` and `r1`, `r2`, or `r3`. |
| `21–24` | `and`, `or`, `xor`, `not` | `op [addr]`| Bitwise logical operations on `acc`. |
| `25` | `cmp` | `op addr` | Compares `acc` with `RAM[addr]` and updates `zf`, `sf`, `cf`. |
| `26` | `compat` | `op` | Hardware compatibility check between donor (`r3`) and patient (`r2`). Sets `zf = 1` if compatible. |
| `27–29` | `jz`, `jn`, `jc` | `op addr` | Conditional jumps based on `zf`, `sf`, and `cf` flags. |
| `30–31` | `push`, `pop` | `op` | Pushes `acc` onto stack or pops top of stack into `acc`. |
| `32–33` | `call`, `ret` | `op [addr]`| Subroutine call (pushes `pc`) and return (pops `pc`). |
| `34` | `putc` | `op` | Outputs `acc` as an ASCII character to the console. |
| `35–36` | `rdf`, `wrf` | `op` | Reads/writes an integer from/to `stock.txt`. |
| `37–38` | `wrr`, `pcr` | `op` | Writes integer/ASCII character to `stock_report.txt`. |

---

##  Application Logic & Workflow

### Blood Type Encoding
Blood types are represented numerically from `0` to `7` and stored sequentially in a 16-byte lookup table (`t0`–`t7`) starting at memory address `2`:

| Code | Memory Label | Table Address |
| :--- | :--- | :--- |
| `0` | `t0` | `2` |
| `1` | `t1` | `4` |
| `2` | `t2` | `6` |
| `3` | `t3` | `8` |
| `4` | `t4` | `10` |
| `5` | `t5` | `12` |
| `6` | `t6` | `14` |
| `7` | `t7` | `16` |

### Command Codes
When prompted at the `Start` loop, the controller accepts the following integer inputs:
* **`0` – `7`:** Request 1 unit of blood for a patient with blood type code `0`–`7`.
* **`8`:** Enter **Restock Mode** (prompts for blood type `0`–`7` followed by unit quantity to add).
* **`-1`:** **Save & Exit** (writes current stock table `t0`–`t7` back to `stock.txt` and halts).
* **Any other integer:** Triggers `BadCode` validation error (outputs `-2` and prints `ERROR`).

### Allocation Algorithm
1. **Initialization (`Init`):** Executes 8 consecutive `rdf` instructions to populate `t0`–`t7` from `stock.txt`.
2. **Compatibility Scan (`Loop` & `Check`):** Iterates through all 8 donor types (`r3 = 0..7`). For each donor type, `compat` evaluates donor compatibility against the patient (`r2`).
3. **Max-Stock Selection:** Among compatible blood types, `cmp bstock` selects the donor type with the **strictly highest current inventory** (`bstock`), recording its code (`bcode`) and memory pointer (`bptr`).
4. **Dispensing or Shortage Alert:**
   * **If available (`bptr != 0`):** Decrements the chosen stock entry by `1`, outputs `[Patient Code, Allocated Code, Remaining Units, Alarm = 0]`.
   * **If unavailable (`bptr == 0`):** Outputs `[Patient Code, -1, 0, Alarm = 1]` and prints `NOBLOOD` to the console.

---

##  File Structure & Setup

```text
├── cpu_processor_final.cpu         # CPU Sim XML machine architecture definition
├── blood bank controller.txt       # Assembly source code for the controller
├── stock.txt                       # Input/Output file storing 8 integer stock counts
└── stock_report.txt                # Output report file channel
```

### Prerequisites & Running
1. Ensure **Java Runtime Environment (JRE)** and **CPU Sim** (v4.x) are installed.
2. Verify the file channel paths in `cpu_processor_final.cpu` match your local directory (currently configured to `C:\Users\Hp\Desktop\stock.txt`).
3. Create `stock.txt` with 8 space- or newline-separated integers representing initial stock levels (e.g., `10 5 8 2 15 4 6 3`).
4. Open **CPU Sim**, load `cpu_processor_final.cpu`, open `blood bank controller.txt`, and select **Assemble, Load & Run**.

---

##  Usage Example

**Initial `stock.txt`:**
```text
5 0 12 3 8 2 4 1
```

**Console Session:**
```text
Input:  2          # Patient requests blood compatible with type 2
Output: 2          # Patient code echo
Output: 2          # Allocated donor type (type 2 had highest compatible stock: 12)
Output: 11         # Remaining units of type 2
Output: 0          # Alarm status: 0 (OK)

Input:  8          # Enter Restock Mode
Input:  1          # Blood type 1
Input:  6          # Add 6 units
Output: 1          # Blood type echo
Output: 6          # New stock total for type 1

Input:  99         # Invalid input test
Output: -2         # Invalid code indicator
Output: ERROR      # ASCII error message

Input:  -1         # Save stock to stock.txt and halt
```
