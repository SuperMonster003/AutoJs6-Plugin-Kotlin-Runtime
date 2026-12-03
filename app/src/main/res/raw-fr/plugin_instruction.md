Kotlin Runtime permet à AutoJs6 d'exécuter directement du code source Kotlin: quand vous exécutez un fichier `.kt` dans AutoJs6, ce plugin le compile avec le compilateur Kotlin 2.3.21 intégré et D8 8.13.17, puis l'exécute dans le processus séparé de ce plugin. Grâce au `context` reçu par la méthode d'entrée, le script utilise des fonctions d'AutoJs6 comme la console, les toasts et le lancement d'applications, et il peut aussi utiliser les coroutines Kotlin.

### Prise en main

1. Vérifiez que ce plugin est activé dans le Centre des plugins d'AutoJs6.
2. Créez un fichier `.kt` dans AutoJs6 (le nom du fichier est libre) et écrivez une classe d'entrée `Main` qui implémente `AutoJsJvmEntry`; voir l'exemple ci-dessous.
3. Exécutez le fichier comme d'habitude: AutoJs6 choisit automatiquement ce plugin pour le compiler et l'exécuter, et la sortie apparaît dans la console d'AutoJs6.

### Fonctionnalités principales

- **Sans ordinateur**: le compilateur s'exécute sur le téléphone; Android Studio et les autres outils ne sont pas nécessaires.
- **Processus séparé**: la compilation et l'exécution ont lieu dans le processus de ce plugin, qui se termine après chaque exécution; les erreurs n'affectent ni AutoJs6 ni les autres scripts.
- **Fonctions d'AutoJs6**: `context` fournit la sortie console, les toasts, une mise en veille que l'arrêt du script peut interrompre et le lancement d'applications.
- **Coroutines**: `runBlocking`, `async`, `delay` et d'autres fonctions de kotlinx.coroutines 1.11.0 sont disponibles; les coroutines sont interrompues quand le script est arrêté.
- **Cache de compilation**: si le code source n'a pas changé, une nouvelle exécution réutilise le résultat de la compilation précédente.
- **Erreurs localisées**: les erreurs de compilation s'affichent dans la console avec leur ligne et leur colonne.

### Utilisation dans les scripts

La classe d'entrée doit s'appeler `Main` et implémenter `AutoJsJvmEntry`:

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

Avec des coroutines, attendez toutes les tâches dans `run` avec `runBlocking`. L'extrait ci-dessous se place dans la fonction `run`, et le fichier doit commencer par `import kotlinx.coroutines.*`:

```kotlin
val total = runBlocking {
    val first = async(Dispatchers.Default) { (1..1000).sum() }
    val second = async(Dispatchers.Default) { (1001..2000).sum() }
    first.await() + second.await()
}
context.console().log("total = $total")
```

- Un seul fichier `.kt` est pris en charge. Les bibliothèques disponibles sont la bibliothèque standard de Kotlin, kotlinx.coroutines et les API système d'Android; les autres fichiers source, les dépendances Maven et les autres JAR ne peuvent pas être utilisés.
- Le processus de ce plugin se termine dès que `run` revient et les tâches en arrière-plan ne continuent pas; attendez donc les coroutines dans `run` et n'utilisez pas `GlobalScope`. Le processus n'a pas de thread d'interface, donc `Dispatchers.Main` n'est pas disponible.
- Chaque exécution (compilation comprise) dure au plus 30 secondes par défaut; quand le script est arrêté, `sleep` et les coroutines sont interrompus immédiatement.

### Prérequis

- Android 8.0 ou version ultérieure et AutoJs6 6.8.0 ou version ultérieure.
- AutoJs6 et ce plugin doivent être signés avec la même signature.
- Ce plugin ne demande aucune autorisation supplémentaire.

### Questions fréquentes

**La compilation signale `Unresolved reference`**

La cause la plus fréquente est un import manquant; les coroutines, par exemple, demandent `import kotlinx.coroutines.*`. Ce plugin ne fournit que la bibliothèque standard de Kotlin et kotlinx.coroutines: les classes d'autres bibliothèques ne peuvent pas être utilisées.

**L'exécution signale `JVM_SOURCE_PROVIDER_BUSY`**

Ce plugin n'exécute qu'un seul script Kotlin à la fois. Attendez la fin du script précédent ou arrêtez-le d'abord dans AutoJs6, puis relancez.

**L'exécution signale `JVM_SOURCE_TIMEOUT`**

L'exécution a dépassé son délai (30 secondes par défaut, compilation comprise). Raccourcissez chaque exécution, par exemple en divisant une grosse tâche en plusieurs exécutions.

**L'exécution signale `JVM_SOURCE_PROVIDER_DISABLED` ou `JVM_SOURCE_PROVIDER_UNTRUSTED`**

Le premier code indique que ce plugin est désactivé dans le Centre des plugins: réactivez-le. Le second indique que ce plugin et AutoJs6 n'ont pas la même signature: vérifiez qu'ils proviennent de la même source de publication.

Toutes les méthodes de `context` sont décrites dans [Documentation d'AutoJs6 > Kotlin Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/kotlinRuntime); pour plus d'informations, voir la [page du projet](https://github.com/SuperMonster003/AutoJs6-Plugin-Kotlin-Runtime).
