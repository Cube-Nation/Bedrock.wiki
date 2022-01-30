Each command handler lives in its own separate java class. So we will start of by creating a new java class that extends the `de.cubenation.bedrock.core.command.Command` class.

```java
public class ExampleCommand extends Command {

    public ExampleCommand (FoundationPlugin plugin, CommandManager commandManager) {
        super(plugin, commandManager);
    }
}
```

To define what happens when the command handler is called, we add a method with the name `execute` to our class, which has an parameter of the type `BedrockChatSender`.

```java
public void execute(BedrockChatSender sender) {

}
```
Each command handler has to have exactly one method that meets these criterias to count as valid.

Theoretically, we now have a working command handler. To be precise, the most minimal one possible.

### Next steps
* [Using command arguments](https://github.com/Cube-Nation/Bedrock/wiki/Using-command-arguments)