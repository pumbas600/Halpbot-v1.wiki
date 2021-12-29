Decorators allow for you to call another method, before invoking the action using the [decorator pattern](https://www.tutorialspoint.com/design_pattern/decorator_pattern.htm). In doing so, you can restrict, or modify how the action is called. It's also possible to add multiple decorators to one action, allowing you to extensively enhance the functionality of an action with very little work.

If you wish to apply a decorator to all actions within a class, you can do this by annotating the class with the decorator. By default, if you also place the same decorator on the action itself, it would be used instead of the one on the class. You can find more information regarding the specific `DecoratorMerge` strategies [here](https://github.com/pumbas600/Halpbot/wiki/Custom-Decorators#decoratormerge).

Halpbot currently has 3 built-in decorators that can be used on any public method annotated with: `@ButtonAction`, `@Command` or `@CustomParameter`:
1. [@Cooldown](https://github.com/pumbas600/Halpbot/wiki/Decorators#cooldown)
2. [@Permission](https://github.com/pumbas600/Halpbot/wiki/Decorators#permission)
3. [@Log](https://github.com/pumbas600/Halpbot/wiki/Decorators#log)

## @Cooldown

This decorator allows you to specify a period of time that a user must wait before being able to invoke an action again. If the user is still cooling down it will temporarily display a `MessageEmbed` telling you how many seconds you have to wait before you can use the action again.

**Example usages:**

<details>
<summary>Show Imports</summary>
<p>

```java
import java.time.temporal.ChronoUnit;

import nz.pumbas.halpbot.actions.annotations.Cooldown;
import nz.pumbas.halpbot.commands.annotations.Command;
import nz.pumbas.halpbot.utilities.Duration;
```

</p>
</details>

```java
@Cooldown(duration = @Duration(30))
@Command(description = "Tests the @Cooldown decorator")
public String cooldown() {
    return "This command has a 30 second cooldown!";
}
```

```java
@Cooldown(duration = @Duration(value = 1, unit = ChronoUnit.MINUTES))
@Command(description = "Tests the @Cooldown decorator")
public String cooldown() {
    return "This command has a 1 minute cooldown!";
}
```

## @Permission

The `@Permission` decorator allows you to specify which [permissions](https://github.com/pumbas600/Halpbot/wiki/Permissions) a user must have if they want to invoke an action. If the user does not have **all** the specified permissions, then the action won't be invoked and a `MessageEmbed` will be temporarily displayed informing you that you lack the permissions to use the action.

Unlike the other built-in decorators, the `@Permission` decorator employes the [`KEEP_BOTH`](https://github.com/pumbas600/Halpbot/wiki/Custom-Decorators#decoratormerge) merge strategy. Because of this, if you annotate both an action and the class containing the action with `@Permission`, both of the permission decorators will be applied to the action. As such, you can define a base permission users must-have for actions in a class while also being able to add additional permissions for specific actions if necessary.

> Permissions allow for role-based restrictions on who can invoke actions. For more information on how they work, including how to create your own permissions refer to the documentation [here](https://github.com/pumbas600/Halpbot/wiki/Permissions).

**Example usages:**

<details>
<summary>Show Imports</summary>
<p>

```java
import org.dockbox.hartshorn.core.annotations.stereotype.Service;

import nz.pumbas.halpbot.commands.annotations.Command;
import nz.pumbas.halpbot.permissions.HalpbotPermissions;
import nz.pumbas.halpbot.permissions.Permission;
```

</p>
</details>

```java
@Permission(HalpbotPermissions.GUILD_OWNER)
@Command(description = "Tests the @Permission decorator")
public String permission() {
    return "This command is restricted to people with the *halpbot.owner.guild* permission";
}
```

```java
@Permission({"halpbot.example.a", "halpbot.example.b"})
@Command(description = "Tests the @Permission decorator")
public String permission() {
    return "This command is restricted to people with the *halpbot.example.a* and *halpbot.example.b* permissions";
}
```

```java
@Service
@Permission("halpbot.example.class")
public class ExamplePermissionCommands
{
    @Command(description = "Testing class level permissions")
    public String classPermission() {
        return "You need the *halpbot.example.class* permission to use this command";
    }

    @Permission("halpbot.example.action")
    @Command(description = "Testing class level permissions")
    public String actionPermission() {
        return "You need the *halpbot.example.user* AND *halpbot.example.action* permissions to use this command";
    }
}
```

## @Log

The `@Log` decorator specifies that an action should be logged whenever it is invoked, allowing for you to easily keep a record of who is using the actions. You also have the option to change the logging level used when logging. By default, this is `DEBUG`.

**Example usages:**

<details>
<summary>Show Imports</summary>
<p>

```java
import nz.pumbas.halpbot.commands.annotations.Command;
import nz.pumbas.halpbot.decorators.log.Log;
import nz.pumbas.halpbot.utilities.LogLevel;
```

</p>
</details>

```java
@Log
@Command(description = "Tests the @Log decorator")
public String log() {
    return "This command is logged when it is invoked";
}
```

```java
@Log(LogLevel.INFO)
@Command(description = "Tests the @Log decorator")
public String log() {
    return "This command is logged when it is invoked";
}
```
When invoked, this causes the following to be logged:
```
20:28:11.308 [ inWS-ReadThread] @ 17272 -> n.p.h.decorators.log.LogDecorator      INFO  - [Bot Testing][general] pumbas600#7051 has invoked the action HalpbotCommands#log()
```

