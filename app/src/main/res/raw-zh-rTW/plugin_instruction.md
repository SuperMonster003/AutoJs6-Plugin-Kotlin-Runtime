Kotlin Runtime 讓 AutoJs6 直接執行 Kotlin 原始碼: 在 AutoJs6 中執行 `.kt` 檔案時, 本外掛用內建的 Kotlin 2.3.21 編譯器與 D8 8.13.17 編譯原始碼, 然後在本外掛的獨立行程中執行. 指令碼透過進入點方法收到的 `context` 使用主控台, toast 與啟動應用程式等 AutoJs6 功能, 也可以使用 Kotlin 協程.

### 開始使用

1. 確認 AutoJs6 外掛中心裡本外掛已啟用.
2. 在 AutoJs6 中新增 `.kt` 檔案 (檔名可以任意), 寫一個實作 `AutoJsJvmEntry` 的進入點類別 `Main`, 範例見下文.
3. 照常執行該檔案: AutoJs6 自動選用本外掛編譯並執行, 輸出顯示在 AutoJs6 的主控台中.

### 主要功能

- **不需電腦**: 編譯器在手機上執行, 不需要 Android Studio 等工具.
- **獨立行程**: 編譯與執行都在本外掛的行程中進行, 每次執行結束後行程即結束; 出錯不影響 AutoJs6 與其他指令碼.
- **AutoJs6 功能**: `context` 提供主控台輸出, toast, 可被停止操作中斷的休眠與啟動應用程式.
- **協程**: 可以使用 kotlinx.coroutines 1.11.0 的 `runBlocking`, `async`, `delay` 等; 停止指令碼時協程隨之中斷.
- **編譯快取**: 原始碼沒有變化時, 再次執行直接使用上次的編譯結果.
- **錯誤定位**: 編譯錯誤顯示在主控台中, 附有行列位置.

### 在指令碼中使用

進入點類別的名稱固定為 `Main`, 須實作 `AutoJsJvmEntry`:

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

使用協程時, 在 `run` 中用 `runBlocking` 等待全部工作完成. 下面的片段寫在 `run` 函式中, 檔案開頭需要 `import kotlinx.coroutines.*`:

```kotlin
val total = runBlocking {
    val first = async(Dispatchers.Default) { (1..1000).sum() }
    val second = async(Dispatchers.Default) { (1001..2000).sum() }
    first.await() + second.await()
}
context.console().log("total = $total")
```

- 只支援單一 `.kt` 檔案. 可用的程式庫為 Kotlin 標準程式庫, kotlinx.coroutines 與 Android 系統介面; 不能引用其他原始檔, Maven 相依項目或其他 JAR.
- 本外掛的行程在 `run` 傳回後即結束, 背景工作不會繼續執行, 所以請在 `run` 中等待協程完成, 不要使用 `GlobalScope`. 行程中沒有介面執行緒, `Dispatchers.Main` 無法使用.
- 每次執行 (包括編譯) 預設最長 30 秒; 停止指令碼時 `sleep` 與協程會立即中斷.

### 執行需求

- Android 8.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- AutoJs6 與本外掛須使用相同的簽章.
- 本外掛不需要額外的權限.

### 常見問題

**編譯時提示 `Unresolved reference`**

最常見的原因是缺少 import, 例如使用協程時需要 `import kotlinx.coroutines.*`. 本外掛只提供 Kotlin 標準程式庫與 kotlinx.coroutines, 其他程式庫中的類別無法使用.

**執行時提示 `JVM_SOURCE_PROVIDER_BUSY`**

本外掛同一時間只執行一個 Kotlin 指令碼. 請等前一個指令碼結束, 或先在 AutoJs6 中停止它, 然後再次執行.

**執行時提示 `JVM_SOURCE_TIMEOUT`**

本次執行超過了時限 (預設 30 秒, 包括編譯). 請縮短單次執行的耗時, 例如把大任務分成多次執行.

**執行時提示 `JVM_SOURCE_PROVIDER_DISABLED` 或 `JVM_SOURCE_PROVIDER_UNTRUSTED`**

前者表示本外掛在外掛中心被關閉, 請重新啟用; 後者表示本外掛與 AutoJs6 的簽章不同, 請確認兩者來自同一發布來源.

`context` 的全部方法見 [AutoJs6 文件 > Kotlin 執行階段 (Kotlin Runtime)](https://supermonster003.github.io/AutoJs6-Documentation/#/kotlinRuntime), 其他資訊見 [專案首頁](https://github.com/SuperMonster003/AutoJs6-Plugin-Kotlin-Runtime).
