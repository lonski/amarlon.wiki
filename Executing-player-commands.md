## CommandExecutor
Command executor contains all command object. When an key press event appears, Command Executor iterates over command objects and calls "accept" method until it returns true - it means that command accepted the key.

## Diagram class
<p align="center">
<a href="http://lonski.pl/img/amarlon/command_structure.png" target="_blank">
<img src="http://lonski.pl/img/amarlon/command_structure.png" width="500"></a>
</p>

## Creating new command
When creating new command you have to rememebr to extend enum CommandId in header file Command.h and add new entry in Command::create function. All the steps are puncted below:

1. Create new command class as a derivee of class Command
2. Implement accept() method
3. Add new entry in CommandId enum
4. Add new entry in command factory method