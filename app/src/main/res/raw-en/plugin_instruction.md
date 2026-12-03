Kotlin Runtime lets AutoJs6 run Kotlin source code directly: when you run a `.kt` file in AutoJs6, this plugin compiles it with the built-in Kotlin 2.3.21 compiler and D8 8.13.17, then runs it in this plugin's separate process. Through the `context` that the entry method receives, the script uses AutoJs6 features such as the console, toasts and app launching, and it can also use Kotlin coroutines.

### Getting started

1. Make sure this plugin is enabled in the AutoJs6 Plugin Center.
2. Create a `.kt` file in AutoJs6 (any file name works) and write an entry class `Main` that implements `AutoJsJvmEntry`; see the example below.
3. Run the file as usual: AutoJs6 picks this plugin automatically to compile and run it, and the output appears in the AutoJs6 console.

### Main features

- **No computer needed**: the compiler runs on the phone, so Android Studio and other tools are not required.
- **Separate process**: compilation and execution happen in this plugin's process, which exits after each run; errors do not affect AutoJs6 or other scripts.
- **AutoJs6 features**: `context` provides console output, toasts, sleeping that the stop action can interrupt, and app launching.
- **Coroutines**: `runBlocking`, `async`, `delay` and more from kotlinx.coroutines 1.11.0 are available; coroutines are interrupted when the script is stopped.
- **Compile cache**: when the source has not changed, running it again reuses the previous compile result.
- **Error locations**: compile errors appear in the console with their line and column.

### Using it in scripts

The entry class must be named `Main` and implement `AutoJsJvmEntry`:

```kotlin
import org.autojs.plugin.jvmsource.api.AutoJsJvmEntry
import org.autojs.plugin.jvmsource.api.JvmScriptContext

class Main : AutoJsJvmEntry {
    override fun run(context: JvmScriptContext): Any {
        context.console().log("Hello from Kotlin")
        context.toast("AutoJs6 Kotlin Runtime")
        context.sleep(500L)
        return 42
    }
}
```

When you use coroutines, wait for all tasks inside `run` with `runBlocking`. The snippet below goes inside the `run` function, and the file needs `import kotlinx.coroutines.*` at the top:

```kotlin
val total = runBlocking {
    val first = async(Dispatchers.Default) { (1..1000).sum() }
    val second = async(Dispatchers.Default) { (1001..2000).sum() }
    first.await() + second.await()
}
context.console().log("total = $total")
```

- Only a single `.kt` file is supported. The available libraries are the Kotlin standard library, kotlinx.coroutines and the Android system APIs; other source files, Maven dependencies and other JARs cannot be used.
- This plugin's process exits once `run` returns, and background tasks do not keep running, so wait for coroutines inside `run` and do not use `GlobalScope`. The process has no UI thread, so `Dispatchers.Main` is not available.
- Each run (compilation included) lasts at most 30 seconds by default; when the script is stopped, `sleep` and coroutines are interrupted at once.

### Requirements

- Android 8.0 or later and AutoJs6 6.8.0 or later.
- AutoJs6 and this plugin must be signed with the same signature.
- This plugin needs no extra permission.

### FAQ

**Compiling reports `Unresolved reference`**

The most common cause is a missing import; coroutines, for example, need `import kotlinx.coroutines.*`. This plugin only provides the Kotlin standard library and kotlinx.coroutines, so classes from other libraries cannot be used.

**The run reports `JVM_SOURCE_PROVIDER_BUSY`**

This plugin runs only one Kotlin script at a time. Wait for the previous script to finish, or stop it in AutoJs6 first, then run again.

**The run reports `JVM_SOURCE_TIMEOUT`**

The run went over its time limit (30 seconds by default, compilation included). Shorten each run, for example by splitting a large task into several runs.

**The run reports `JVM_SOURCE_PROVIDER_DISABLED` or `JVM_SOURCE_PROVIDER_UNTRUSTED`**

The first means this plugin is turned off in the Plugin Center; enable it again. The second means this plugin and AutoJs6 have different signatures; make sure both come from the same release source.

See [AutoJs6 documentation > Kotlin Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/kotlinRuntime) for every method of `context`, and the [project homepage](https://github.com/SuperMonster003/AutoJs6-Plugin-Kotlin-Runtime) for more information.
