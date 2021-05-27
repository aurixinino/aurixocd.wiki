## Use

this command perform step by step CPU debug activity. With that you can execute one instruction and display the modified CPU registers, and the decoded form of the instruction executed.
Once the tool is in execution and the User Interactive interface is activated (e.g. when tool prompt is '>Enter command:'), you can:
* `t`: to execute the program currently in memory from the current instruction pointer (e.g. 'IP 0xA0000020') and display the modification done to theCPU registers.

The trace (t) command executes:
1. capture CPU registers (D0..15 / A0..5) content before instruction execution 
2. execute the instruction as the Instruction Pointer (IP also called PC) is pointing to
3. capture CPU registers (D0..15 / A0..5) content after instruction execution 
4. display only the registers that have been modified due to the instruction execution


## Examples

### Executes one instruction and displays the modified CPU registers
IP 0x8000026E State Running  Enter command: rsthlt
<br>IP 0xA0000020 State Debug    Enter command: **t**

<br>PC@0xA0000020 INSTRUCTION 0xF8000091 (MOVH.A - Move High to Address - MOVH.AA[c], const16)
<br> modify the following registers:
<br>   A15=0xF8000528 => A15=0x80000000
<br>
<br>IP 0xA0000024 State Debug    Enter command:

## Tutorial
See: https://aurixocd.blogspot.com/2021/04/lets-build-our-own-on-chip-debugger_28.html