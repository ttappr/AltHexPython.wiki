Welcome to the AltHexPython wiki!

This was a HexChat plugin I threw together that shares the same features as the existing plugin but supports multi-threaded Python plugins in an entirely different way. All HexChat API calls are required to execute on HexChat's main thread. Delegates are provided that wrap API calls and can be invoked from other threads. When a Delegate is invoked, it invokes the wrapped callable on the main thread.

There are also some additions such as a full set of symbolic values for things like flags and IRC color codes. And the Python Console it provides has syntax highlighting (code colorization).

I have the Windows project files set up for VS 2017. The DLL can be built independently of HexChat (which uses 2015). Just place the work folder in the 'plugins' folder of the HexChat project and build only this module. For Linux, the meson.build file in the root of the HexChat project needs a small update: replace 'c_std=gnu89' with 'c_std=gnu11' at the top of the file, then build the HexChat project ('meson build' on the command line, followed by 'ninja -C build'). Place the DLL or .so (Linux) in the user's AppData\roaming\hexchat\addons folder (Windows) or .config/hexchat/addons (Linux).

The plugin is not set up right now to autoload .py files on startup. Just issue /load <pythonplugin.py> to load Python plugins. Use /mpy console to get to the console, or /mpy exec to issue commands from any other window.

Example using a synchronous Delegate to invoke code the API from a thread: <br>

`>>> from hexchat import synchronous as sc`  
`>>> r = None`  
`>>> def threadfunc(): global r; r = sc.get_list('channels')`  
`>>> t = threading.Thread(target=threadfunc)`  
`>>> t.start()`  
`>>> r`  
`[channels_item(channel='#hexchat', channelkey='', chanmodes='eIbq,k,flj,CFLMPQScgimnprstz', chantypes='#', context=Context(network='elitebnc', channel='#hexchat'), flags=1397401, id=0, lag=186, maxmodes=4, network='elitebnc', nickmodes='ov', nickprefixes='@+', queue=0, server='kornbluth.freenode.net', type=2, users=303),`  
 
 `channels_item(channel='#python', channelkey='', chanmodes='eIbq,k,flj,CFLMPQScgimnprstz', chantypes='#', context=Context(network='elitebnc', channel='#python'), flags=1397401, id=0, lag=186, maxmodes=4, network='elitebnc', nickmodes='ov', nickprefixes='@+', queue=0, server='kornbluth.freenode.net', type=2, users=1888)]`  
