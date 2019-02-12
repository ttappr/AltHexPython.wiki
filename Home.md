Welcome to the AltHexPython wiki!

* Thread-safe Delegates for HexChat API.
* Synchronous and asynchronous invokation models.
* Single global Console interpreter accessible via any window.
* Code colorization in Console.
* Multi-line statements in Console.
* Symbolic values from tables in HexChat API (color codes, mask values, etc.)
* Intuitive `__repr__()` text for objects.
* Trying out a redesign of the lib that loads Python plugins as modules all in the same main interpreter. If this pans out, it will simplify the code of the DLL and enable support for sensitive modules without any special features to get around the subinterpreter limitations.

This was a HexChat plugin I threw together that shares the same features as the existing plugin but supports multi-threaded Python plugins in an entirely different way. All HexChat API calls are required to execute on HexChat's main thread. Delegates are provided that wrap API calls and can be invoked from other threads. When a Delegate is invoked, it invokes the wrapped callable on the main thread.

There are also some additions such as a full set of symbolic values for things like flags and IRC color codes. And the Python Console it provides has syntax highlighting (code colorization). The Console also allows multiline statements similar to the interactive mode of other shells.

Currently working on the main interpreter interface. This provides a way for subinterpreters to load and interact with sensitive modules via transparent proxies. This may have general use for any project using subinterpreters.

64bit binaries for Linux and Windows are included in the sources. To build, the work folder of this project can be placed in the 'plugins' folder of the hexchat project. It should build on Linux per the instructions on how to build hexchat.

The plugin doesn't currently autoload .py files on startup. Just issue '/load <pythonplugin.py>' to load Python plugins. Use '/mpy console' to get to the console, or '/mpy exec' to issue commands from any other window.

Example using a synchronous Delegate to invoke the API from a thread: 

`>>> from hexchat import synchronous as sc`  
`>>> r = None`  
`>>> def threadfunc(): global r; r = sc.get_list('channels')`  
`>>> t = threading.Thread(target=threadfunc)`  
`>>> t.start()`  
`>>> r`  
`[channels_item(channel='#hexchat', channelkey='', chanmodes='eIbq,k,flj,CFLMPQScgimnprstz', chantypes='#', context=Context(network='elitebnc', channel='#hexchat'), flags=1397401, id=0, lag=186, maxmodes=4, network='elitebnc', nickmodes='ov', nickprefixes='@+', queue=0, server='kornbluth.freenode.net', type=2, users=303),`  
 
 `channels_item(channel='#python', channelkey='', chanmodes='eIbq,k,flj,CFLMPQScgimnprstz', chantypes='#', context=Context(network='elitebnc', channel='#python'), flags=1397401, id=0, lag=186, maxmodes=4, network='elitebnc', nickmodes='ov', nickprefixes='@+', queue=0, server='kornbluth.freenode.net', type=2, users=1888)]`  
