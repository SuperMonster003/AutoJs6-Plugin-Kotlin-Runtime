Kotlin Runtime は AutoJs6 で Kotlin のソースコードを直接実行できるようにします. AutoJs6 で `.kt` ファイルを実行すると, 本プラグインは内蔵の Kotlin 2.3.21 コンパイラと D8 8.13.17 でソースコードをコンパイルし, 本プラグインの独立したプロセスで実行します. スクリプトはエントリーメソッドが受け取る `context` を通じて, コンソール, toast, アプリの起動などの AutoJs6 の機能を使え, Kotlin のコルーチンも使えます.

### はじめに

1. AutoJs6 のプラグインセンターで本プラグインが有効になっていることを確認します.
2. AutoJs6 で `.kt` ファイルを新規作成し (ファイル名は自由です), `AutoJsJvmEntry` を実装したエントリークラス `Main` を書きます. 例は下記を参照してください.
3. いつも通りファイルを実行します. AutoJs6 が自動的に本プラグインを選んでコンパイルと実行を行い, 出力は AutoJs6 のコンソールに表示されます.

### 主な機能

- **パソコン不要**: コンパイラはスマートフォン上で動くため, Android Studio などのツールは要りません.
- **独立したプロセス**: コンパイルと実行は本プラグインのプロセスで行われ, プロセスは実行のたびに終了します. エラーが起きても AutoJs6 や他のスクリプトに影響しません.
- **AutoJs6 の機能**: `context` はコンソール出力, toast, 停止操作で中断できるスリープ, アプリの起動を提供します.
- **コルーチン**: kotlinx.coroutines 1.11.0 の `runBlocking`, `async`, `delay` などが使えます. スクリプトを停止するとコルーチンも中断されます.
- **コンパイルキャッシュ**: ソースコードが変わっていなければ, 再実行時は前回のコンパイル結果をそのまま使います.
- **エラー位置の表示**: コンパイルエラーは行と列の位置付きでコンソールに表示されます.

### スクリプトでの使い方

エントリークラスの名前は `Main` に固定で, `AutoJsJvmEntry` を実装する必要があります:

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

コルーチンを使うときは, `run` の中で `runBlocking` を使ってすべての処理の完了を待ちます. 次の断片は `run` 関数の中に書き, ファイルの先頭には `import kotlinx.coroutines.*` が必要です:

```kotlin
val total = runBlocking {
    val first = async(Dispatchers.Default) { (1..1000).sum() }
    val second = async(Dispatchers.Default) { (1001..2000).sum() }
    first.await() + second.await()
}
context.console().log("total = $total")
```

- 対応するのは 1 つの `.kt` ファイルだけです. 使えるライブラリは Kotlin 標準ライブラリ, kotlinx.coroutines と Android のシステム API で, 他のソースファイル, Maven の依存関係や他の JAR は使えません.
- 本プラグインのプロセスは `run` が戻るとすぐに終了し, バックグラウンドの処理は続きません. そのため `run` の中でコルーチンの完了を待ち, `GlobalScope` は使わないでください. プロセスには UI スレッドがないため, `Dispatchers.Main` は使えません.
- 1 回の実行 (コンパイルを含む) は既定で最長 30 秒です. スクリプトを停止すると `sleep` とコルーチンはすぐに中断されます.

### 動作要件

- Android 8.0 以降, AutoJs6 6.8.0 以降.
- AutoJs6 と本プラグインは同じ署名である必要があります.
- 本プラグインは追加の権限を必要としません.

### よくある質問

**コンパイル時に `Unresolved reference` と表示される**

最も多い原因は import の書き忘れです. たとえばコルーチンには `import kotlinx.coroutines.*` が必要です. 本プラグインが提供するのは Kotlin 標準ライブラリと kotlinx.coroutines だけで, 他のライブラリのクラスは使えません.

**実行時に `JVM_SOURCE_PROVIDER_BUSY` と表示される**

本プラグインが同時に実行する Kotlin スクリプトは 1 つだけです. 前のスクリプトが終わるのを待つか, 先に AutoJs6 で停止してから, もう一度実行してください.

**実行時に `JVM_SOURCE_TIMEOUT` と表示される**

実行が制限時間 (既定 30 秒, コンパイルを含む) を超えました. 大きな処理を複数回の実行に分けるなどして, 1 回あたりの実行時間を短くしてください.

**実行時に `JVM_SOURCE_PROVIDER_DISABLED` または `JVM_SOURCE_PROVIDER_UNTRUSTED` と表示される**

前者は本プラグインがプラグインセンターでオフになっていることを示すので, 再び有効にしてください. 後者は本プラグインと AutoJs6 の署名が異なることを示すので, 両者が同じ配布元から入手したものか確認してください.

`context` のすべてのメソッドは [AutoJs6 ドキュメント > Kotlin Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/kotlinRuntime) を, その他の情報は [プロジェクトページ](https://github.com/SuperMonster003/AutoJs6-Plugin-Kotlin-Runtime) を参照してください.
