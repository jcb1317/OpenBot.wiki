## ```openbot.Plugin```

###### ```__init__()```
Nothing

###### ```command(func, name, **kwargs)```
Decorator to declare a coroutine as a bot command. 
The coroutine has to take two arguments: bot (openbot.Bot) and msg (discord.Message)

###### Parameters:
* func: The coroutine to set
* name: The name this command should be invoked with
* kwargs (Optional): Static information to be stored with this command (Reserved for future use)

###### ```on_load(bot)```
Function to be called when a plugin has finished loading.

Meant to be overriden in custom Plugin subclasses

###### Parameters:
* bot: The `openbot.Bot` instance the plugin was loaded into