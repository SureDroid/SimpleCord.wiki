## Commands are the main focus of the SimpleCord framework.
Our goal is to make it as simple as possible to quickly make and register token-based commands while easily providing parameters, so that you, the developer, don't have to rewrite or create new code.

Let's introduce you to the main part of the command,
### The @Command Annotation:
There are two places you can register a command, a class and a method. _We will go into detail on how we define the command later, but for now, know that you can slap an @Command annotation onto a class or method, and it will automatically be detected and registered._

This is the main way you will register a command. The ``@Command`` Annotation provides a variety of parameters you can use to define a command, but let's talk about the main ones here.

