_Written for HalpBot-Core-1.0.1_

In HalpBot, method parameters are automatically assumed to be command arguments except in the following 3 situations:
1. The parameter type extends `GenericEvent` (E.g: `MessageReceivedEvent`). Instead, it'll pass the `MessageReceivedEvent` that JDA received when the command was called.

2. The parameter type extends `AbstractCommandAdapter` (E.g: `TokenCommandAdapter`). Instead, it'll pass the `TokenCommandAdapter` that the command is registered to.

3. The parameter is annotated with `@Source`. This tells HalpBot that the parameter is meant to be extracted from the `MessageReceivedEvent` (Just so that you don't have to).

## Supported Types

HalpBot comes with built-in parsers that handle the most commonly used types.

| Type           | Notes
|----------------|-----------------------------------
| Byte/byte      |
| Short/short    |
| Integer/int    |
| Long/long      |
| Float/float    |
| Double/double  |
| Character/char |
| Boolean/bool   | `true` is considered to be any of: _true_, _yes_, _t_, _y_ (Not case-sensitive). Anything else will be `false`
| String         | By default this only captures a single word
| Enums          | Not case-sensitive
| List           | Returns `ArrayList`. By default, you need to surround the elements with _[...]_
| Set            | Returns `HashSet`. By default, you need to surround the elements with _[...]_
| Arrays         | By default, you need to surround the elements with _[...]_
| TextChannel    | A text channel specified by _#channel-name_. Note: For performance reasons, if you just need the id use a `long` annotated with `@Id(TextChannel.class)`
| User           | The user specified by _@username_. Note: For performance reasons, if you just need the id use a `long` annotated with `@Id(User.class)`
| Member         | The member specified by _@username_. Note: For performance reasons, if you just need the id use a `long` annotated with `@Id(Member.class)`
| Default Object Parser | See [this](https://github.com/pumbas600/HalpBot/wiki/Command-Arguments#custom-objects) for more information
| MessageReceivedEvent | Returns the `MessageReceivedEvent` that invoked the command
| AbstractCommandAdapter | Returns the `AbstractCommandAdapter` that the command is registered to

## Built-In Annotations

Command arguments can be annotated to adjust how they're parsed by HalpBot.

### Remaining
_Supported Types:_ String

Returns the rest of the arguments as a single `String`.

```java
private final Map<String, String> definitions = new HashMap<>();

@Command(alias = "define", description = "Adds a description for a word to the dictionary")
public String define(String word, @Remaining String definition) {
    word = word.toLowerCase(Locale.ROOT);
    if (this.definitions.containsKey(word))
        return "That word is already defined in the dictionary as: " + this.definitions.get(word);
    else {
        this.definitions.put(word, definition);
        return "Added the word '" + word + "' to the dictionary";
    }
}
```
_Usage:_ $define HalpBot A robust JDA command framework

### Source
_Supported Types:_ MessageChannel, TextChannel, PrivateChannel, User (Message Author), Guild, ChannelType

Retrieves the specified type from the `MessageReceivedEvent` that invoked the command.

```java
@Command(alias = "ping", description = "Pings the person who calls this command")
public String ping(@Source User author) {
    return "Haha... " + author.getAsMention();
}
```
_Usage:_ $ping

### Unrequired
_Supported Types:_ All

Marks a parameter as optional. If that parameter is not present, you can specify a default value as a string, this will then be parsed just as though it had been an argument used in the invocation of the command. This default value is null unless specified.  

```java
@Command(alias = "ban", description = "Bans a user from the discord server", permissions = Permission.BAN_MEMBERS)
public String ban(@Source Guild guild, User user,
                  @Remaining @Unrequired("No reason specified") String reason) {

    guild.ban(user, 0).reason(reason).queue();
    return user.getName() + " has been banned from the server";
}
```
_Usage:_ $ban @pumbas600 _or_ $ban @pumbas600 For being too cool


```java
@Command(alias = "unrequiredDemo")
public void unrequiredDemo(@Unrequired("[]") List<Double> numbers) {
    // If no numbers are specified, then 'numbers' will be an empty list due to the '[]' in the @Unrequired parameter.
}
```
_Usage:_ $unrequiredDemo _or_ $unrequiredDemo [1 3 4 5.4 3.1]

### Implicit
_Supported Types:_ List, Set, Arrays

Allows you to use `Collections` as arguments when invoking commands without explicitly surrounding the elements with _[...]_. Do note that this is greedy and will keep adding elements to the `Collection` until the next argument being parsed is not of the correct type.

```java
@Command(alias = "average", description = "Returns the average of the specified numbers")
public double average(@Implicit List<Double> numbers) {
    double total = numbers.stream()
        .reduce(0D, Double::sum);
    return total / numbers.size();
}
```
_Usage:_ $average 10 6.1 5.3 18.4

### Id
_Supported Types:_ Long/long

Parses the id of the specified type as a `long`. This is useful if you only require the id of one of a `User`, or `Member` as retrieving the actual `User` or `Member` objects can be expensive if they're not cached. The specified type supports: `User`, `Member` and `TextChannel`. Note: JDA doesn't recommend caching their objects as they can become invalidated and no longer able to perform requests. Refer to [here](https://github.com/DV8FromTheWorld/JDA#entity-deletion) for more information.

```java
private final Set<Long> cursedUsers = new HashSet<>();

@Command(alias = "curse", description = "Adds the specified user to the cursed list")
public String curse(@Id(User.class) long id) {
    this.cursedUsers.add(id);
    return "They have been cursed!";
}
```
_Usage:_ $curse @pumbas600

### Unmodifiable 
_Supported Types:_ List, Set

You can easily make collection arguments unmodifiable, simply by adding the `@Unmodifiable` attribute to it. 



## Custom Objects


## Reflections


## Custom Type Parsers