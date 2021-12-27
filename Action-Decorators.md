Action decorators allow for you to call another method, before invoking the action using the [decorator pattern](https://www.tutorialspoint.com/design_pattern/decorator_pattern.htm).

Halpbot currently has 3 built-in decorators that can be used on any public method annotated with: `@ButtonAction`, `@Command`, `@CustomParameter`:
1. `@Cooldown`
2. `@Permission`
3. `@Log`

### @Cooldown

