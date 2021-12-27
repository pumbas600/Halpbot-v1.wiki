Decorators allow for you to call another method, before invoking the action using the [decorator pattern](https://www.tutorialspoint.com/design_pattern/decorator_pattern.htm). In doing so, you can restrict, or modify how the action is called.

Halpbot currently has 3 built-in decorators that can be used on any public method annotated with: `@ButtonAction`, `@Command`, `@CustomParameter`:
1. [@Cooldown](https://github.com/pumbas600/Halpbot/wiki/Decorators#cooldown)
2. [@Permission](https://github.com/pumbas600/Halpbot/wiki/Decorators#permission)
3. [@Log](https://github.com/pumbas600/Halpbot/wiki/Decorators#log)

### @Cooldown

This decorator allows you to specify a period of time that a user must wait before being able to invoke an action again. If the user is still cooling down it will temporarily display a `MessageEmbed` telling you how many seconds you have to wait before you can use the action again.

**Example usages:**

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

### @Permission

### @Log



