Contains methods for connecting and communicating with the FPAA.

`void setConfig(int baud, byte dataBits, byte stopBits, byte parity, byte flowControl)`
 - Set baud rate, data bit, stop bit, parity bit, and flow control for the device

`boolean connect()`
 - Connect to the device, returns `true` if no connection issues occured.

`void disconnect()`
 - Disconnect from the device

`void setReadTime(int time)`
 - Set the amount of time allocated for a read
 - If the device is busy, the thread may lock for `time` milliseconds
 - If there is a lot to write (e.g. a memory dump) the thread may end before everything has been written
 - Default is 5000 milliseconds

`boolean running()`
 - Check if the device is running (`true`) or not running (`false`)
 - May take up to `Driver.readTime` milliseconds to check; set `readTime` using `void setReadTime(int time)`

`void sleep(int n_millis)`
 - Sleep the driver thread for a set length of time, without throwing an exception
 
`boolean programData(byte[] data)`
 - Programs data to the device and puts the device in run mode

`boolean programDataAndWait(byte[] data)`
 - Runs `programData(data)` and waits for the device to finish running the program

`void printAllRegisters()`
 - Helpful debugging function which prints the contents of all device registers

`byte[] readMem(int start_address, int length)`
 - Read `length` words from memory, starting at address `start_address`, and return them as a `byte[]` array, where each byte corresponds to half a word
 - Can use `Utils.toInts` and `Utils.toDoubles` to convert the returned array, where each int or double in the resulting array corresponds to a single word

`boolean writeMem(int start_address, byte / int / char ... data)`
 - Write data to the device, starting at address `start_address`
 - Returns `true` if the data was written, `false` otherwise