### Snoop the I2c traffic between the MCU and the BMS IC during various states:
 * Charger connected
 * Start charging
 * Stop charging
 * Going to sleep
 * Delivering power

This should allow us to get the info we need to program the controller correctly, and use the same settings the original FW does, in particular regarding cell voltages, cutoffs, etc.

### Snoop data between pack and vacuum
 * Work out protocol and snoop the data (which it seems to be!) between the vacuum cleaner and the pack, to ensure we can impersonate the pack correctly.
 
