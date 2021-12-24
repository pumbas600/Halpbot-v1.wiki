Bots created using Halpbot-Core require 2 things:
1. A `bot-config.properties` file in your `resources` folder, which allows you to easily configure your bot
2. A class extending the `Bot` interface, which is used to bootstrap your bot

## bot-config.properties

This property file allows you to configure different aspects of Halpbot. Depending on which [adapters](https://github.com/pumbas600/Halpbot/wiki/Halpbot-Adapters) your bot is using, different properties may be required.

> **Note:** If your config file is not named `bot-config.properties` and not located at `resources/bot-config.properties` it won't be found by Halpbot

These properties are summarised below:

### displayConfiguration
- *default value*: `nz.pumbas.halpbot.configurations.SimpleDisplayConfiguration`
- *used by*: `HalpbotCore`

A fully qualified class name for the `DisplayConfiguration` to be used by Halpbot and is used to display messages. Along with the default `SimpleDisplayConfiguration` (which just displays objects directly) there is also `nz.pumbas.halpbot.configurations.EmbedStringsDisplayConfiguration`, which displays any strings as a `MessageEmbed`. 

You can use your own custom `DisplayConfiguration` by specifying a class that implements the `DisplayConfiguration` interface.

### ownerId
- *default value*: Must be specified
- *used by*: `HalpbotCore`

The id of the bot owner.

### usageBuilder
- *default value*: `nz.pumbas.halpbot.commands.usage.TypeUsageBuilder`
- *used by*: `CommandAdapter`

A fully qualified class name for the `UsageBuilder` to be used by the `CommandAdapter` when building commands. There are two built-in usage builders, `nz.pumbas.halpbot.commands.usage.TypeUsageBuilder` which builds command usage based on the type of command parameters and `nz.pumbas.halpbot.commands.usage.NameUsageBuilder` which uses command parameter names to build the command usage.

> **Note:** The `NameUsageBuilder` requires parameter names to be preserved. This can be done in Gradle by adding the following to your `build.gradle` file:

```gradle
tasks.withType(JavaCompile) {
    options.compilerArgs << '-parameters'
}
```

### defaultPrefix
- *default value*: Must be specified if using `CommandAdapter`
- *used by*: `CommandAdapter`

The default prefix that should be used by commands unless a guild-specific prefix has been set.

### Example Config File

```properties
usageBuilder=nz.pumbas.halpbot.commands.usage.NameUsageBuilder
ownerId=111111111111111111
defaultPrefix=$
```