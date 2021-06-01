## Use
Dump a memory range, so displaying their value at run-time. Such can be achieved by: `dump <address> <size>`.

## Examples

### SRAM value 4 words dump
IP 0x80000294 State Running  Enter command: dump 0x60000000 4

resulting into:
0x60000000: 0x00000007 0x01312D00 0x11223344 0x00000610

### SRAM value 8 words dump
IP 0x80000294 State Running  Enter command: dump 0x60000000 8

resulting into:
0x60000000: 0x00000007 0x01312D00 0x11223344 0x00000610
0x60000010: 0x00040017 0x00000000 0x55667788 0x00000987

## Tutorial
See: https://aurixocd.blogspot.com/2021/06/lets-modify-variables-values-at-run-time.html
See: https://aurixocd.blogspot.com/2021/04/lets-build-our-own-on-chip-debugger_18.html