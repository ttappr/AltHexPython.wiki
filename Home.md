Welcome to the AltHexPython wiki!

This was a HexChat plugin I threw together that shares the same features as the existing plugin but supports multi-threaded Python plugins in an entirely different way. All HexChat API calls are required to execute on HexChat's main thread. Delegates are provided that wrap API calls and can be invoked from other threads. When a Delegate is invoked, it invokes the wrapped callable on the main thread.

There are also some additions such as a full set of symbolic values for things like flags and IRC color codes. And the Python Console it provides has syntax highlighting (code colorization).

I have the Windows project files set up for VS 2017. The DLL can be built independently of HexChat (which uses 2015). Just place the work folder in the 'plugins' folder of the HexChat project and build only this module. For Linux, the meson.build file in the root of the HexChat project needs a small update: replace 'c_std=gnu89' with 'c_std=gnu11' at the top of the file, then build the HexChat project ('meson build' on the command line, followed by 'ninja -C build'). Place the DLL or .so (Linux) in the user's AppData\roaming\hexchat\addons folder (Windows) or .config/hexchat/addons (Linux).

The plugin is not set up right now to autoload .py files on startup. Just issue /load <pythonplugin.py> to load Python plugins. Use /mpy console to get to the console, or /mpy exec to issue commands from any other window.

Example using an asynchronous Delegate to invoke code on the main thread: <br>
` >>> import hexchat as hc<br/>`
 `>>> import threading as th<br/>`
 `>>> import traceback as tb<br/>`
 `>>> r = None<br/>`
 `>>> def raiseserror(): raise Exception("Error!")<br/>`
 `>>> re_delg = hc.Delegate(raiseserror, True)<br/>`
 `>>> def threadfunc(): global r; r = re_delg()<br/>`
 `>>> t = th.Thread(target=threadfunc)<br/>`
 `>>> t.start()<br/>`
 `>>> r<br/>`
 `<hexchat.AsyncResult object at 0x7fe9cc11d4b0><br/>`
 `>>> r.error<br/>`
 `Exception('Error!',)<br/>`
 `>>> tb.print_tb(r.error.__traceback__)<br/>`
   `File "<string>", line 1, in raiseserror`

