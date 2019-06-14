# Info

Modmail has 5 permissions levels, each level has different more permissions. 
The levels are:
- Owner [5]
- Administrator [4]
- Moderator [3]
- Supporter [2]
- Regular [1]

To see which commands are available to which permission you can see the numbers next to the command in the help menu. 

![alt text](https://i.imgur.com/At1FlBO.png?4 "Example of Level Indicators")



# Setup

You can add permissions in 4 different ways, they are
Adding a level to a role
Adding a command to a role
Adding a level to a user
Adding a command to a user


*[p] = bot's prefix - defaults to ``?``*

*permission command default is ``permissions`` and has a global alias of ``perms``*

### Adding a level to a role

``[p]permissions add level [level] [role mention, name, or ID]``

Examples:

``[p]permissions add level Owner @Owner``

``[p]permissions add level Administrator H-Admin``

``[p]permissions add level Moderator 548495258829455361``

**NOTE: As of [v2.24.1](https://github.com/kyb3r/modmail/blob/master/CHANGELOG.md#v2241) you must use the FULL name (ie. Administrator or Moderator) numbers (ie. 4 or 3) will NOT work**

### Adding a command to a role

``[p]permissions add command [command] [role mention, name, or ID]``

Examples:

``[p]permissions add command ping @Staff``

``[p]permissions add command contact Support``

``[p]permissions add command permissions 567941643978801162``

### Adding a level to a user

``[p]permissions add level [level] [user mention, username, or ID]``

Examples:

``[p]permissions add level Owner @Stephen#2806``

``[p]permissions add level Administrator kyb3r``

``[p]permissions add level Moderator 229695200082132993``


**NOTE: As of [v2.24.1](https://github.com/kyb3r/modmail/blob/master/CHANGELOG.md#v2241) you must use the FULL name (ie. Administrator or Moderator) numbers (ie. 4 or 3) will NOT work**

### Adding a command to a user

``[p]permissions add command [command] [user mention, username or ID]``

Examples:

``[p]permissions add command ping @Stephen#2806``

``[p]permissions add command contact kyb3r``

``[p]permissions add command permissions 229695200082132993``
