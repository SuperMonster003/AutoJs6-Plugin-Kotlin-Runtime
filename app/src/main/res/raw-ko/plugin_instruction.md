Kotlin Runtime은 AutoJs6가 Kotlin 소스 코드를 바로 실행하게 합니다. AutoJs6에서 `.kt` 파일을 실행하면 이 플러그인이 내장된 Kotlin 2.3.21 컴파일러와 D8 8.13.17을 사용해 소스 코드를 컴파일한 다음 이 플러그인의 별도 프로세스에서 실행합니다. 스크립트는 진입 메서드가 받는 `context`를 통해 콘솔, toast, 앱 실행 등 AutoJs6 기능을 사용하며 Kotlin 코루틴도 쓸 수 있습니다.

### 시작하기

1. AutoJs6 플러그인 센터에서 이 플러그인이 활성화되어 있는지 확인합니다.
2. AutoJs6에서 `.kt` 파일을 새로 만들고 (파일 이름은 자유입니다) `AutoJsJvmEntry`를 구현하는 진입 클래스 `Main`을 작성합니다. 예시는 아래를 참고하세요.
3. 평소처럼 파일을 실행합니다. AutoJs6가 이 플러그인을 자동으로 선택해 컴파일하고 실행하며, 출력은 AutoJs6 콘솔에 표시됩니다.

### 주요 기능

- **컴퓨터 불필요**: 컴파일러가 휴대폰에서 실행되므로 Android Studio 같은 도구가 필요 없습니다.
- **별도 프로세스**: 컴파일과 실행은 이 플러그인의 프로세스에서 이루어지며, 프로세스는 실행이 끝날 때마다 종료됩니다. 오류가 나도 AutoJs6와 다른 스크립트에 영향을 주지 않습니다.
- **AutoJs6 기능**: `context`는 콘솔 출력, toast, 중지 동작으로 중단할 수 있는 대기, 앱 실행을 제공합니다.
- **코루틴**: kotlinx.coroutines 1.11.0의 `runBlocking`, `async`, `delay` 등을 쓸 수 있으며, 스크립트를 중지하면 코루틴도 함께 중단됩니다.
- **컴파일 캐시**: 소스 코드가 바뀌지 않았으면 다시 실행할 때 이전 컴파일 결과를 그대로 사용합니다.
- **오류 위치 표시**: 컴파일 오류는 줄과 열 위치와 함께 콘솔에 표시됩니다.

### 스크립트에서 사용하기

진입 클래스의 이름은 `Main`으로 고정되며 `AutoJsJvmEntry`를 구현해야 합니다:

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

코루틴을 쓸 때는 `run` 안에서 `runBlocking`으로 모든 작업이 끝날 때까지 기다립니다. 아래 코드 조각은 `run` 함수 안에 쓰며, 파일 맨 앞에 `import kotlinx.coroutines.*`가 필요합니다:

```kotlin
val total = runBlocking {
    val first = async(Dispatchers.Default) { (1..1000).sum() }
    val second = async(Dispatchers.Default) { (1001..2000).sum() }
    first.await() + second.await()
}
context.console().log("total = $total")
```

- 하나의 `.kt` 파일만 지원합니다. 사용할 수 있는 라이브러리는 Kotlin 표준 라이브러리, kotlinx.coroutines, Android 시스템 API이며 다른 소스 파일, Maven 의존성이나 다른 JAR는 사용할 수 없습니다.
- 이 플러그인의 프로세스는 `run`이 반환되면 바로 종료되고 백그라운드 작업은 계속되지 않으므로, `run` 안에서 코루틴이 끝나기를 기다리고 `GlobalScope`는 쓰지 마세요. 프로세스에 UI 스레드가 없어 `Dispatchers.Main`은 사용할 수 없습니다.
- 한 번의 실행 (컴파일 포함) 은 기본적으로 최대 30초이며, 스크립트를 중지하면 `sleep`과 코루틴은 즉시 중단됩니다.

### 요구 사항

- Android 8.0 이상, AutoJs6 6.8.0 이상.
- AutoJs6와 이 플러그인은 같은 서명을 사용해야 합니다.
- 이 플러그인은 추가 권한이 필요하지 않습니다.

### 자주 묻는 질문

**컴파일 시 `Unresolved reference`가 표시되는 경우**

가장 흔한 원인은 import 누락입니다. 예를 들어 코루틴에는 `import kotlinx.coroutines.*`가 필요합니다. 이 플러그인은 Kotlin 표준 라이브러리와 kotlinx.coroutines만 제공하므로 다른 라이브러리의 클래스는 사용할 수 없습니다.

**실행 시 `JVM_SOURCE_PROVIDER_BUSY`가 표시되는 경우**

이 플러그인은 한 번에 하나의 Kotlin 스크립트만 실행합니다. 이전 스크립트가 끝날 때까지 기다리거나 먼저 AutoJs6에서 중지한 뒤 다시 실행하세요.

**실행 시 `JVM_SOURCE_TIMEOUT`이 표시되는 경우**

실행이 제한 시간 (기본 30초, 컴파일 포함) 을 넘었습니다. 큰 작업을 여러 번의 실행으로 나누는 등 한 번의 실행 시간을 줄이세요.

**실행 시 `JVM_SOURCE_PROVIDER_DISABLED` 또는 `JVM_SOURCE_PROVIDER_UNTRUSTED`가 표시되는 경우**

앞의 것은 이 플러그인이 플러그인 센터에서 꺼져 있다는 뜻이므로 다시 활성화하세요. 뒤의 것은 이 플러그인과 AutoJs6의 서명이 다르다는 뜻이므로 둘이 같은 배포처에서 받은 것인지 확인하세요.

`context`의 모든 메서드는 [AutoJs6 문서 > Kotlin Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/kotlinRuntime)에서, 그 밖의 정보는 [프로젝트 페이지](https://github.com/SuperMonster003/AutoJs6-Plugin-Kotlin-Runtime)에서 확인하세요.
