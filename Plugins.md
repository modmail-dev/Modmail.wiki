# Guidelines
To get approved and officially verified, you need to ensure you follow these guidelines:
- Supporting Python 3.7 (and above)
- No malicious intent
- The plugin cannot be a feature pending to be added into [Modmail](https://github.com/kyb3r/modmail/issues). You can submit a PR to add it into core modmail.
- Core modmail still needs to 100% function.
- Cog name cannot be the same as any current class (`Core`, `Modmail`)
- Cannot be the same class name as another approved plugin

# Creating Plugins
We use [discord.py](https://discordpy.readthedocs.io/en/latest/) for the bot and plugins take the form of [Cog](https://discordpy.readthedocs.io/en/latest/ext/commands/cogs.html).

Short example:
```py
from discord.ext import commands

class MyCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.Cog.listener()
    async def on_message(self, message):
        print(message.content)

    @commands.command()
    async def say(self, ctx, *, message):
        await ctx.send(message)

def setup(bot):
    bot.add_cog(MyCog(bot))
```

## Folder Structure
Your plugin has to be uploaded on Github on a **public repository** (private repositories might be supported in the future). Repository folder structure has to be as follows:
```yaml
root:
    plugin_name:
        ..
        plugin_name.py
        requirements.txt [optional]
    plugin_name:
        ..
        plugin_name.py
        requirements.txt [optional]
```

The plugin will be loaded with something similar to
```py
bot.load_extension('username.plugin_name.plugin_name')
```

To install a plugin that is not in the official registry, type:

```
?plugin add githubusername/plugin_name/plugin_name
```
An example of a plugin can be seen at [`fourjr/modmail-plugins`](https://github.com/fourjr/modmail-plugins) or any of the plugins in our [registry](https://github.com/kyb3r/modmail/blob/master/plugins/registry.json).

## Database Interfacing
Do **not** interact with `bot.db` directly. Fetch a partition and use it:
```python
def __init__(self, bot):  # in the class init
    self.coll = bot.plugin_db.get_partition(self)
```

`self.coll` is a [motor.motor_asyncio.AsyncIOMotorCollection](https://motor.readthedocs.io/en/stable/api-asyncio/asyncio_motor_collection.html)

## Additional PIP requirements
Create a [`requirements.txt` file](https://pip.pypa.io/en/stable/user_guide/#requirements-files) in the plugin folder. Packages listed here would be installed via something similar to the following command:
```
python3 -m pip install -r requirements.txt --user -q -q
```

## Exposed events

The bot dispatches custom events in order to aid plugin developers to extend Modmail functionality.

Currently, we have two custom events:
- `on_plugin_ready` which is dispatched when the plugin is fully loaded and ready to be used.
- `on_thread_ready` which is dispatched when a thread channel is created and the `genesis_message` (info embed) is sent.

e.g. 

```py
@commands.Cog.listener()
async def on_thread_ready(self, thread):
    msg = thread.genesis_message
    ... # do stuff
```


## Approval request
Create a [Pull Request](https://github.com/kyb3r/modmail/pulls) adding your plugin into [`plugins/registry.json`](https://github.com/kyb3r/modmail/blob/master/plugins/registry.json) and we will take a look at it.