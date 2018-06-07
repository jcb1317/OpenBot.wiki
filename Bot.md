## ```openbot.Bot```

###### ```__init__(prefix, *plugins)```
###### Parameters:
* prefix: The bot prefix to be used for your bot
* plugins (Optional): Plugins to be loaded initially

###### ```command(func, name, **kwargs)```
Decorator to declare a coroutine as a bot command.
The coroutine has to take two arguments: `bot` (openbot.Bot) and `msg` (discord.Message)
###### Parameters:
* func: The coroutine to set
* name: The name this command should be invoked with
* kwargs (Optional): Static information to be stored with this command (Reserved for future use) 

###### ```load_plugins(*plugins)```
Loads plugins after `__init__` has been called
###### Parameters:
* plugins: Plugins to load

###### ```reply(message)```
This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutines)

A shorthand for `discord.Client().send_message()`

Sends a message to the channel the calling command was invoked in
###### Parameters
* message: The message text to send

###### ```wait_for_answer(timeout=None, check=None, content=None)```
This function is a [coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutines)

A shorthand for `discord.Client().wait_for_message()`

Wait for an Answer from the person in the channel who invoked the calling command.
###### Parameters
* timeout (Optional): Timeout as described in the official [discord.py Documentation](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.wait_for_message)
* check (Optional): Check as described in the official [discord.py Documentation](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.wait_for_message)
* content (Optional): Content check as described in the official [discord.py Documentation](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.wait_for_message)