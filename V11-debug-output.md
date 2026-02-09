Some debug output:

If you power up a pack without a vacuum cleaner, and listen on the UART debug pins (so this is on the side of the pack, next to programming header, *NOT* the pins that communicate with the cleaner), you get the following output:

[debug_output.txt](https://github.com/user-attachments/files/25195218/debug_output.txt)

This is, at least partly, designed to be human-readable, and gives the temperature outputs, the voltages of each of the cells, and the state.
Some version info:

`0248FB.00.20.002.0007`

`release - b3d6ba0`

`Config 21700403 660000`

A series of logged events, I think, about idle/discharge etc, then a repeated 'current status' line, with cell voltages, thermistor readouts, then the pack signs out with:

`***Sleep***`


I'm guessing that RQTimeout indicates that there was no comms to a cleaner, so the pack goes to sleep.