Kotlin Runtime permite que AutoJs6 ejecute directamente código fuente Kotlin: cuando ejecuta un archivo `.kt` en AutoJs6, este plugin lo compila con el compilador Kotlin 2.3.21 integrado y D8 8.13.17, y luego lo ejecuta en el proceso independiente de este plugin. Mediante el `context` que recibe el método de entrada, el script usa funciones de AutoJs6 como la consola, los toasts y el inicio de aplicaciones, y también puede usar las corrutinas de Kotlin.

### Primeros pasos

1. Compruebe que este plugin está activado en el Centro de plugins de AutoJs6.
2. Cree un archivo `.kt` en AutoJs6 (el nombre del archivo es libre) y escriba una clase de entrada `Main` que implemente `AutoJsJvmEntry`; vea el ejemplo más abajo.
3. Ejecute el archivo como de costumbre: AutoJs6 elige automáticamente este plugin para compilarlo y ejecutarlo, y la salida aparece en la consola de AutoJs6.

### Funciones principales

- **Sin ordenador**: el compilador se ejecuta en el teléfono, así que no hacen falta Android Studio ni otras herramientas.
- **Proceso independiente**: la compilación y la ejecución ocurren en el proceso de este plugin, que termina después de cada ejecución; los errores no afectan a AutoJs6 ni a otros scripts.
- **Funciones de AutoJs6**: `context` ofrece salida de consola, toasts, una espera que la acción de detener puede interrumpir e inicio de aplicaciones.
- **Corrutinas**: están disponibles `runBlocking`, `async`, `delay` y otras funciones de kotlinx.coroutines 1.11.0; las corrutinas se interrumpen al detener el script.
- **Caché de compilación**: si el código fuente no ha cambiado, una nueva ejecución reutiliza el resultado de la compilación anterior.
- **Errores localizados**: los errores de compilación aparecen en la consola con su línea y columna.

### Uso en scripts

La clase de entrada debe llamarse `Main` e implementar `AutoJsJvmEntry`:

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

Si usa corrutinas, espere a todas las tareas dentro de `run` con `runBlocking`. El fragmento siguiente va dentro de la función `run`, y el archivo necesita `import kotlinx.coroutines.*` al principio:

```kotlin
val total = runBlocking {
    val first = async(Dispatchers.Default) { (1..1000).sum() }
    val second = async(Dispatchers.Default) { (1001..2000).sum() }
    first.await() + second.await()
}
context.console().log("total = $total")
```

- Solo se admite un único archivo `.kt`. Las bibliotecas disponibles son la biblioteca estándar de Kotlin, kotlinx.coroutines y las API del sistema Android; no se pueden usar otros archivos fuente, dependencias de Maven ni otros JAR.
- El proceso de este plugin termina en cuanto `run` devuelve y las tareas en segundo plano no siguen ejecutándose, así que espere a las corrutinas dentro de `run` y no use `GlobalScope`. El proceso no tiene hilo de interfaz, por lo que `Dispatchers.Main` no está disponible.
- Cada ejecución (incluida la compilación) dura como máximo 30 segundos de forma predeterminada; al detener el script, `sleep` y las corrutinas se interrumpen de inmediato.

### Requisitos

- Android 8.0 o posterior y AutoJs6 6.8.0 o posterior.
- AutoJs6 y este plugin deben estar firmados con la misma firma.
- Este plugin no necesita permisos adicionales.

### Preguntas frecuentes

**La compilación indica `Unresolved reference`**

La causa más habitual es un import que falta; las corrutinas, por ejemplo, necesitan `import kotlinx.coroutines.*`. Este plugin solo ofrece la biblioteca estándar de Kotlin y kotlinx.coroutines, así que no se pueden usar clases de otras bibliotecas.

**La ejecución indica `JVM_SOURCE_PROVIDER_BUSY`**

Este plugin ejecuta un solo script Kotlin a la vez. Espere a que termine el script anterior o deténgalo primero en AutoJs6, y vuelva a ejecutar.

**La ejecución indica `JVM_SOURCE_TIMEOUT`**

La ejecución superó su límite de tiempo (30 segundos de forma predeterminada, incluida la compilación). Acorte cada ejecución, por ejemplo dividiendo una tarea grande en varias ejecuciones.

**La ejecución indica `JVM_SOURCE_PROVIDER_DISABLED` o `JVM_SOURCE_PROVIDER_UNTRUSTED`**

El primero significa que este plugin está desactivado en el Centro de plugins: actívelo de nuevo. El segundo significa que este plugin y AutoJs6 tienen firmas distintas: asegúrese de que ambos procedan de la misma fuente de publicación.

Todos los métodos de `context` están en [Documentación de AutoJs6 > Kotlin Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/kotlinRuntime); más información en la [página del proyecto](https://github.com/SuperMonster003/AutoJs6-Plugin-Kotlin-Runtime).
