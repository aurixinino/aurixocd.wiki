## Use

this group of commands the step by step CPU debug activity. With that you can run, stop and step the execution of the selected CPU (also called core in a multi-core system on chip - as AURIX products).
Once the tool is in execution and the User Interactive interface is activated (e.g. when tool prompt is '>Enter command:'), you can:
* `run`: to execute the program currently in memory from the current instruction pointer (e.g. 'IP 0xA0000020')
* `g`: to execute ('go') the program currently in memory from the current instruction pointer (e.g. 'IP 0xA0000020')
* `stop`: to stop the current program execution 
* `step`: to execute the current instruction and then stop again
* `step <steps>`: to execute a 'steps' number of instructions and then stop again
* `trace`: to execute one instruction and display the modified CPU registers, and the decoded form of the instruction executed (see [debug trace](https://github.com/aurixinino/aurixocd/wiki/Debug:-trace-(t)))

## Examples

### Runs the program currently in memory
<br>IP 0xA0000020 State Debug    Enter command: **g**

### Runs the program currently in memory
<br>IP 0xA0000020 State Debug    Enter command: **run**

### Stops the program execution
<br>IP 0x8000362E State Running  Enter command: **stop**

### Step the core execution
<br>IP 0xA0000020 State Debug    Enter command: **step**
<br>IP 0xA0000024 State Debug    Enter command: **step**
<br>IP 0x800014CE State Debug    Enter command: **step**
**Note:** at each 'step' command the IP address is increased. In case of linear execution the IP increments by +4h (32bit machine, 4x 8bits). In case of jump execution the IP will be not be adjacent to the previous addresses.

### repeated Steps
<br>IP 0x800014D0 State Debug    Enter command: rsthlt
<br>IP 0xA0000020 State Debug    Enter command: **step 3**
<br>IP 0x800014C6 State Debug    Enter command:

### trace
<br>IP 0x800014C6 State Debug    Enter command: **t**

