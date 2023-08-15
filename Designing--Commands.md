## 🍾 Designing Commands

> **Caution**
>
> Before we dive in, when using Nexus, it's advised to avoid employing the `event.interaction.respondLater()` methods provided by Javacord. This is due to the special handling of middleware in Nexus, which necessitates coordination between the command and middleware. Instead, it's recommended to use `event.respondLater()` or `event.respondLaterAsEphemeral()`.
> 
> An even more streamlined option is auto-deferring, which takes care of these scenarios for you. To learn more, refer to [Auto-deferring Responses](auto-deferring-responses).

Designing commands within Nexus is straightforward and elegant. However, before we delve into command design, it's essential to grasp some foundational guidelines that Nexus enforces:

1. Commands must have distinct names. If you need to reuse a name, you can modify one of the commands with the `@IdentifiableAs` annotation for indexing purposes.
2. You must implement the `NexusHandler` interface for the command to be recognized by the engine.
3. Each command must include a name and description field, as Discord requires.

With these principles in mind, you can begin crafting a command by creating a class that implements the `NexusHandler` interface:

```kotlin
object PingCommand: NexusHandler {
    override fun onEvent(event: NexusCommandEvent) {
        // Command logic will be added here
    }
}
```

However, this alone won't suffice. To make it a recognized command, you need to provide the `name` and `description` fields:

```kotlin
object PingCommand: NexusHandler {
    val name: String = "ping"
    val description: String = "Ping, Pong!"

    override fun onEvent(event: NexusCommandEvent) {
        // Command logic will be added here
    }
}
```

This simple structure creates a basic command. Let's delve deeper and add some functionality:

```kotlin
object PingCommand: NexusHandler {
    val name: String = "ping"
    val description: String = "Ping, Pong!"

    override fun onEvent(event: NexusCommandEvent) {
        val server = event.server.orElseThrow()
        
        // Nexus provides two response options: auto-deferring and manual response.
        // The example here demonstrates auto-deferred responses.
        event.autoDefer(ephemeral = false) {
            return@autoDefer NexusMessage.with {
                setContent("Hello ${server.name}")
            }
        }
        
        // Alternatively, you can manually respond like this:
        // event.respondNowWith("Hello ${server.name}!")
    }
}
```

At this point, the command responds with a simple message like "Hello {server}!" However, there's a challenge: we can't ensure that it's executed within a server context. Not to worry, Nexus has a solution in the form of **middlewares** and **afterwares**, concepts commonly found in many web frameworks.

## Read More
Learn more about different features discussed here:
- [**Command Interceptors (middleware, afterware)**](command-interceptors)
- [**Auto-Deferring Responses**](auto-deferring-responses)