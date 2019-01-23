Welcome to the AltHexPython wiki!

This was a HexChat plugin I threw together that shares the same features as the existing plugin but supports multi-threaded Python plugins in an entirely different way. All HexChat API calls are required to execute on HexChat's main thread. Delegates are provided that wrap API calls and can be invoked from other threads. When a Delegate is invoked, it invokes the wrapped callable on the main thread.

There are also some additions such as a full set of symbolic values for things like flags and IRC color codes. And the Python Console it provides has syntax highlighting (code colorization).