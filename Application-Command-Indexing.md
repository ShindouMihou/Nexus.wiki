Nexus prioritizes performance, and to achieve this goal, we utilize command indexing. This indexing links command names, guild (server) identifiers (snowflake), and command identifiers (snowflake), allowing us to determine which handler should manage each event. An index is crucial for efficient event handling.

By default, we implement a basic in-memory index that gradually populates over time. This basic, in-memory index continually improves performance as the framework indexes events. However, for even greater performance, it's possible to employ a persisted index that doesn't clear itself after restarts.

## Index Stores

Nexus recently introduced modularity to index stores, enabling developers to create their own custom index stores. To understand the change and how the framework selects event handlers, we recommend reading [Pull Request #8](https://github.com/ShindouMihou/Nexus/pull/8#issuecomment-1300671317) first. In essence, an index store is a storage facility capable of storing the following data:
```kotlin
data class NexusMetaIndex(val command: String, val applicationCommandId: Long, val server: Long?)
```

To craft your own index store, you need to implement the [`IndexStore`](https://github.com/ShindouMihou/Nexus/blob/1.0.0-beta/src/main/java/pw/mihou/nexus/core/managers/indexes/IndexStore.kt) interface. Refer to our implementation of [`InMemoryIndexStore`](https://github.com/ShindouMihou/Nexus/blob/1.0.0-beta/src/main/java/pw/mihou/nexus/core/managers/indexes/defaults/InMemoryIndexStore.kt) as an example. Once your index store is ready, instruct Nexus to utilize it with the following line:
```kotlin
Nexus.commandManager.indexStore = <your index store>
```

Afterward, the framework will populate your index store with indexes during command synchronization or explicit indexing. If you wish to manually trigger indexing, either synchronize the commands or use the `CommandManager`:
```kotlin
Nexus.commandManager.index()
```