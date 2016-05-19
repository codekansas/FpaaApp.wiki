

`String join(byte / char ... data)`
 - Serialize data as a string of hex data (similar to `toHex`)
 - Example: `join(0x12, 0x23) -> "0x12 0x23"`

`int toInt(byte... data)`
 - Converts a byte array into a single integer
 - Example: `toInt(0x11, 0x11) -> 0x1111`

`int[] toInts(byte... b)`
 - Convert the output of a device memory read to a list of integers, where each integer represents a single word of the device memory
 - Example: `toInts(0x11, 0x12, 0x13, 0x14) -> { 0x1112, 0x1314 }`

`double[] toDoubles(int... t)`
 - Converts an array of integers to an array of doubles

`double[] toDoubles(byte... b)`
 - Combines `toInts` and `toDoubles`, e.g. returns `toDoubles(toInts(b))`

`byte[] swapBytes(byte... data)`
 - Swaps each pair of bytes in-place
 - Example: `b = { 0x01, 0x02, 0x03, 0x04 }; swapBytes(b) -> b = { 0x02, 0x01, 0x04, 0x03 }`

`byte[] reverse(byte... data)`
 - Reverse a byte array in-place
 - Example: `b = { 0x01, 0x02, 0x03, 0x04 }; swapBytes(b) -> b = { 0x04, 0x03, 0x02, 0x01 }`

`byte[] toByte(char... data)`
 - Converts an array of chars to bytes, where the first byte is the least significant byte of the first char
 - Example: { 0x1234, 0x5678 } -> { 0x34, 0x12, 0x78, 0x56 }

`byte[] toByte(int... data)`
 - Converts an array of ints to bytes, where the first byte is the least significant byte of the first int
 - Example: { 0x1234, 0x5678 } -> { 0x34, 0x12, 0x78, 0x56 }

`Map<String,byte[]> getZipContents(String path)`
 - Unzips data in a zip file into byte arrays mapped by their file names

`byte[] parseHexAscii(byte[] b)`
 - Basically Integer.parseInt(n, 16)
 - Bytes are ASCII-encoded hex values (e.g. "0x5000")
 - This was necessary for doing a particular operation.

`byte[] compileElf(byte[] data) throws IOException`
 - Convert ELF binary data to the bytes to program to the MSP430

`void interpreter(InputStream in, PrintStream out)`
 - Tool for converting commands to MSP430 bytes
 - Usually done from the command line, e.g. `interpreter(System.in, System.out)`

`void uninterpreter(InputStream in, PrintStream out)`
 - Tool for converting MSP430 bytes to commands
 - Usually done from the command line, e.g. `uninterpreter(System.in, System.out)`

`byte compile(String command, String action)`
 - Turn a command and an action into a bit representation
 - Mostly used internally

`String uncompile(byte output)`
 - Given a binary command, figure out what it is in as assembly language
 - Mostly used internally