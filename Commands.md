## Commands are the main focus of the SimpleCord framework.
Our goal is to make it as simple as possible to quickly make and register token-based commands while easily providing parameters, so that you, the developer, don't have to rewrite or create new code.

Let's introduce you to the main part of the command,
### The @Command Annotation:
There are two places you can register a command, on a class and on a method. _We will go into detail on how we define the command later, but for now, know that you can slap an @Command annotation onto a class or method, and it will automatically be detected and registered.

This is the main way you will register a command. The ``@Command`` Annotation provides a variety of parameters you can use to define a command. Let's go through them. *Note for all examples here, I use the default command prefix ``!``, but remember you can set it to whatever you want.*

#### String
* Name | This is the name of the command and how you execute your code. For example, if you set the name to ``ping``, you can use your command by sending a message with ``!ping``.
* Desc | Shorthand for description, it is helpful when telling users what a command does. You can see it in action with the default provided command, ``!help``. It is normally required unless you have disabled default commands.
* Usage + Example | These are also additional parameters that can be used to easily provide your users with knowledge on how to use a command. Try setting the values and testing it out using ``!help``.

#### Boolean
* Hidden | A parameter to say if the command should be listed on the help page, or hidden.
* ServerOnly | Use if you want to restrict the command to only be used on servers.
* Async | Run the command on a new thread to prevent slowing down detection for other incoming messages. (Use if whatever * programming you are executing may take a while to complete)

#### Arrays
* Aliases (String) | Other aliases you want the command to be executed by. Note: When trying to get a command by name (in code), using its alias won't work.
* Roles (String) | Roles that the user who sends the command must have on the server to execute the command.
* Permissions (PermissionType) | Permissions that the user who sends the command must have on the server to execute the command.

Additionally, if you want to make a command only be able to run by the ``ServerOwner`` or the ``BotOwner``, just set that string to the value of roles. This overrides all the roles you have (as it limits the command to one person).



