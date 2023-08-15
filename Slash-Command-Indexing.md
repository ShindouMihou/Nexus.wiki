Nexus has performance as one of its priorities, therefore, in order to achieve this performance, we perform indexing on the commands, linking the command names, guild (server) identifier (snowflake), and the command identifier (snowflake) together, allowing us to match which handler will handle which event. As such, it is important for us to have an index.

By default, we employ a basic in-memory index that is filled over time. With this basic, in-memory index, we achieve higher performance over time as the framework indexes over time, but if we want to achieve an even higher performance than such, we'll need to employ a persisted index, which does not clear itself after restarts.

## Index Stores

Recently, Nexus modularized the index store, allowing developers to create their own index stores. You can read more about this change in [Pull Request #8](https://github.com/ShindouMihou/Nexus/pull/8#issuecomment-1300671317), we highly recommend reading it beforehand to understand how the framework decides which handler handles an event. In summary, an index store is simply a store that can store the following data:
```kotlin
data class NexusMetaIndex(val command: String, val applicationCommandId: Long, val server: Long?)
```

To create your own index store, you'll have to implement the [`IndexStore`](https://github.com/ShindouMihou/Nexus/blob/1.0.0-beta/src/main/java/pw/mihou/nexus/core/managers/indexes/IndexStore.kt) interface, for example, you can look into how our [`InMemoryIndexStore`](https://github.com/ShindouMihou/Nexus/blob/1.0.0-beta/src/main/java/pw/mihou/nexus/core/managers/indexes/defaults/InMemoryIndexStore.kt) was implemented. Once you've implemented your own index store, you can make Nexus use it by using:
```kotlin
Nexus.commandManager.indexStore = <your index store>
```

After that, the framework will push indexes to your index store during command synchronization, or when explicitly told to index. If you want the framework to explicitly index, you can either synchronize the commands or use the `CommandManager`:
```kotlin
Nexus.commandManager.index()
```