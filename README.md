1-Bit Memory Cell (Read/Write).
Implements a 1-bit memory cell storing a single value (0 or 1).
Supports two modes: Read and Write.
A control wire switches between Read and Write modes.
HOW IT WORKS
One LED toggles continuously, acting like a clock signal.
The other LED displays the current mode (ON = Write mode, OFF = Read mode).
In Write Mode:
User inputs 0 or 1 (by switching a wire either to supply or ground on the breadboard).
Memory cell stores that value.
In Read Mode:
Stored value is displayed (displayed through the LED2).
