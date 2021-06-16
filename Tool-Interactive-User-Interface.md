The tool starts with a simple interactive user interface, such is a kind of clone of the famous and old-style DOS Debug. 

<table style="width:100%">
  <tr>
    <th>Description</th>
    <th>Long Command</th>
    <th>Short Command</th>
    <th>Guide Link</th>
  </tr>
  <tr>
    <td>Control CPU Execution</td>
    <td> run, stop, step </td>
    <td>g: run (go), t: trace</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-run,-stop,-step">Debug:-run,-stop,-step</a> - <br>
         <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-trace-(t)">Debug: trace</a> </td>
 </tr>
  <tr>
    <td>Core registers</td>
    <td>n.a.</td>
    <td>r</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-register-(r)">Debug: r</a> </td>
 </tr>
  <tr>
    <td>Reset (and Halt)</td>
    <td>rst, rsthlt</td>
    <td> N.A.</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-reset-(rst)">Debug: reset</a> - <br>
         <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-reset-and-halt-(rsthlt)">Debug: reset and halt</a> </td>
 </tr>
  <tr>
    <td>Set IP breakpoint</td>
    <td>bpt</td>
    <td> N.A.</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-bpt">Debug: bpt</a> </td>
 </tr>
  <tr>
    <td>Dump memory</td>
    <td>dump</td>
    <td>d</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-Dump">Debug: dump</a> </td>
 </tr>
  <tr>
    <td>ASCII viewer</td>
    <td>ascii</td>
    <td>a</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-ASCII">Debug: ascii</a> </td>
 </tr>
  <tr>
    <td>ASCII seek</td>
    <td>seek</td>
    <td>s</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-Seek">Debug: seek</a> </td>
 </tr>
  <tr>
    <td>Read 32 bit word</td>
    <td>read</td>
    <td>r32</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-read">Debug: read</a> </td>
 </tr>
  <tr>
    <td>Read 8 bit byte</td>
    <td>r8</td>
    <td>r8</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-r8">Debug: r8</a> </td>
 </tr>
  <tr>
    <td>Write 32 bit word</td>
    <td>write</td>
    <td>w32</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-write">Debug: write</a> </td>
 </tr>
  <tr>
    <td>Write 8 bit byte</td>
    <td>w8</td>
    <td>w8</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-w8">Debug: w8</a> </td>
 </tr>
  <tr>
    <td>Change JTAG frequency</td>
    <td>frequ</td>
    <td>n.a</td>
    <td> <a href="https://github.com/aurixinino/aurixocd/wiki/Debug:-frequ">Debug: frequ</a> </td>
 </tr>
  <tr>
    <td>Help</td>
    <td>help</td>
    <td>?</td>
    <td> </td>
 </tr>
  <tr>
    <td>Exit</td>
    <td>exit</td>
    <td>q</td>
    <td> </td>
 </tr>
</table>

**Note:** the command list is growing and will have to be updated. In any case the tool display the available interactive command line with the help command '?', so always reference to it!

## Tutorial
See: https://aurixocd.blogspot.com/2021/04/lets-build-our-own-on-chip-debugger_27.html