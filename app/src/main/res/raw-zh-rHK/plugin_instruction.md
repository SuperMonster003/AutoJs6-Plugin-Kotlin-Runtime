Kotlin Runtime 讓 AutoJs6 直接運行 Kotlin 源碼: 在 AutoJs6 中運行 `.kt` 文件時, 本插件用內置的 Kotlin 2.3.21 編譯器與 D8 8.13.17 編譯源碼, 然後在本插件的獨立進程中執行. 腳本透過入口方法收到的 `context` 使用控制台, toast 與啟動應用等 AutoJs6 功能, 也可以使用 Kotlin 協程.

### 開始使用

1. 確認 AutoJs6 插件中心裏本插件已啟用.
2. 在 AutoJs6 中新建 `.kt` 文件 (文件名可以任意), 寫一個實現 `AutoJsJvmEntry` 的入口類 `Main`, 示例見下文.
3. 照常運行該文件: AutoJs6 自動選用本插件編譯並執行, 輸出顯示在 AutoJs6 的控制台中.

### 主要功能

- **無需電腦**: 編譯器在手機上運行, 不需要 Android Studio 等工具.
- **獨立進程**: 編譯與執行都在本插件的進程中進行, 每次運行結束後進程即退出; 出錯不影響 AutoJs6 與其他腳本.
- **AutoJs6 功能**: `context` 提供控制台輸出, toast, 可被停止操作中斷的休眠與啟動應用.
- **協程**: 可以使用 kotlinx.coroutines 1.11.0 的 `runBlocking`, `async`, `delay` 等; 停止腳本時協程隨之中斷.
- **編譯緩存**: 源碼沒有變化時, 再次運行直接使用上次的編譯結果.
- **錯誤定位**: 編譯錯誤顯示在控制台中, 帶有行列位置.

### 在腳本中使用

入口類的名稱固定為 `Main`, 須實現 `AutoJsJvmEntry`:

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

使用協程時, 在 `run` 中用 `runBlocking` 等待全部任務完成. 下面的片段寫在 `run` 函數中, 文件開頭需要 `import kotlinx.coroutines.*`:

```kotlin
val total = runBlocking {
    val first = async(Dispatchers.Default) { (1..1000).sum() }
    val second = async(Dispatchers.Default) { (1001..2000).sum() }
    first.await() + second.await()
}
context.console().log("total = $total")
```

- 只支援單個 `.kt` 文件. 可用的庫為 Kotlin 標準庫, kotlinx.coroutines 與 Android 系統接口; 不能引用其他源文件, Maven 依賴或其他 JAR.
- 本插件的進程在 `run` 返回後即退出, 後台任務不會繼續運行, 所以請在 `run` 中等待協程完成, 不要使用 `GlobalScope`. 進程中沒有界面線程, `Dispatchers.Main` 不可用.
- 每次運行 (包括編譯) 預設最長 30 秒; 停止腳本時 `sleep` 與協程會立即中斷.

### 運行要求

- Android 8.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- AutoJs6 與本插件須使用相同的簽名.
- 本插件不需要額外的權限.

### 常見問題

**編譯時提示 `Unresolved reference`**

最常見的原因是缺少 import, 例如使用協程時需要 `import kotlinx.coroutines.*`. 本插件只提供 Kotlin 標準庫與 kotlinx.coroutines, 其他庫中的類無法使用.

**運行時提示 `JVM_SOURCE_PROVIDER_BUSY`**

本插件同一時間只運行一個 Kotlin 腳本. 請等前一個腳本結束, 或先在 AutoJs6 中停止它, 然後再次運行.

**運行時提示 `JVM_SOURCE_TIMEOUT`**

本次運行超過了時限 (預設 30 秒, 包括編譯). 請縮短單次運行的耗時, 例如把大任務分成多次運行.

**運行時提示 `JVM_SOURCE_PROVIDER_DISABLED` 或 `JVM_SOURCE_PROVIDER_UNTRUSTED`**

前者表示本插件在插件中心被關閉, 請重新啟用; 後者表示本插件與 AutoJs6 的簽名不同, 請確認兩者來自同一發佈來源.

`context` 的全部方法見 [AutoJs6 文檔 > Kotlin 運行時 (Kotlin Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/kotlinRuntime), 其他信息見 [項目主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-Kotlin-Runtime).
