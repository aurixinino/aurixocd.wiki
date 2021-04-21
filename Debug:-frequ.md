## Use
to change the JTAG frequency and therefore adapt the communication speed between the DAS wiggler and the target device. The command 'freq' can be used, as:
`frequ <f_hz>`

## Examples

### change the JTAG frequency to 1MHz
IP 0x800002B4 State Running  Enter command: **frequ** 1000000

resulting in:
`Frequency set to 1000 kHz`

