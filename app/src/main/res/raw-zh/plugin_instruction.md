Kotlin Runtime 让 AutoJs6 直接运行 Kotlin 源码: 在 AutoJs6 中运行 `.kt` 文件时, 本插件用内置的 Kotlin 2.3.21 编译器与 D8 8.13.17 编译源码, 然后在本插件的独立进程中执行. 脚本通过入口方法收到的 `context` 使用控制台, toast 与启动应用等 AutoJs6 功能, 也可以使用 Kotlin 协程.

### 开始使用

1. 确认 AutoJs6 插件中心里本插件已启用.
2. 在 AutoJs6 中新建 `.kt` 文件 (文件名可以任意), 写一个实现 `AutoJsJvmEntry` 的入口类 `Main`, 示例见下文.
3. 照常运行该文件: AutoJs6 自动选用本插件编译并执行, 输出显示在 AutoJs6 的控制台中.

### 主要功能

- **无需电脑**: 编译器在手机上运行, 不需要 Android Studio 等工具.
- **独立进程**: 编译与执行都在本插件的进程中进行, 每次运行结束后进程即退出; 出错不影响 AutoJs6 与其他脚本.
- **AutoJs6 功能**: `context` 提供控制台输出, toast, 可被停止操作中断的休眠与启动应用.
- **协程**: 可以使用 kotlinx.coroutines 1.11.0 的 `runBlocking`, `async`, `delay` 等; 停止脚本时协程随之中断.
- **编译缓存**: 源码没有变化时, 再次运行直接使用上次的编译结果.
- **错误定位**: 编译错误显示在控制台中, 带有行列位置.

### 在脚本中使用

入口类的名称固定为 `Main`, 须实现 `AutoJsJvmEntry`:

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

使用协程时, 在 `run` 中用 `runBlocking` 等待全部任务完成. 下面的片段写在 `run` 函数中, 文件开头需要 `import kotlinx.coroutines.*`:

```kotlin
val total = runBlocking {
    val first = async(Dispatchers.Default) { (1..1000).sum() }
    val second = async(Dispatchers.Default) { (1001..2000).sum() }
    first.await() + second.await()
}
context.console().log("total = $total")
```

- 只支持单个 `.kt` 文件. 可用的库为 Kotlin 标准库, kotlinx.coroutines 与 Android 系统接口; 不能引用其他源文件, Maven 依赖或其他 JAR.
- 本插件的进程在 `run` 返回后即退出, 后台任务不会继续运行, 所以请在 `run` 中等待协程完成, 不要使用 `GlobalScope`. 进程中没有界面线程, `Dispatchers.Main` 不可用.
- 每次运行 (包括编译) 默认最长 30 秒; 停止脚本时 `sleep` 与协程会立即中断.

### 运行要求

- Android 8.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- AutoJs6 与本插件须使用相同的签名.
- 本插件不需要额外的权限.

### 常见问题

**编译时提示 `Unresolved reference`**

最常见的原因是缺少 import, 例如使用协程时需要 `import kotlinx.coroutines.*`. 本插件只提供 Kotlin 标准库与 kotlinx.coroutines, 其他库中的类无法使用.

**运行时提示 `JVM_SOURCE_PROVIDER_BUSY`**

本插件同一时间只运行一个 Kotlin 脚本. 请等前一个脚本结束, 或先在 AutoJs6 中停止它, 然后再次运行.

**运行时提示 `JVM_SOURCE_TIMEOUT`**

本次运行超过了时限 (默认 30 秒, 包括编译). 请缩短单次运行的耗时, 例如把大任务分成多次运行.

**运行时提示 `JVM_SOURCE_PROVIDER_DISABLED` 或 `JVM_SOURCE_PROVIDER_UNTRUSTED`**

前者表示本插件在插件中心被关闭, 请重新启用; 后者表示本插件与 AutoJs6 的签名不同, 请确认两者来自同一发布来源.

`context` 的全部方法见 [AutoJs6 文档 > Kotlin 运行时 (Kotlin Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/kotlinRuntime), 其他信息见 [项目主页](https://github.com/SuperMonster003/AutoJs6-Plugin-Kotlin-Runtime).
