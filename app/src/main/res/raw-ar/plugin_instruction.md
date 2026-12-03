تتيح Kotlin Runtime لـ AutoJs6 تشغيل الشيفرة المصدرية بلغة Kotlin مباشرة: عند تشغيل ملف `.kt` في AutoJs6 تترجم هذه الإضافة الشيفرة بمترجم Kotlin 2.3.21 المدمج و D8 8.13.17, ثم تنفذها في عملية مستقلة لهذه الإضافة. ومن خلال `context` الذي تتلقاه دالة الدخول يستخدم السكربت ميزات AutoJs6 مثل وحدة التحكم و toast وتشغيل التطبيقات, ويمكنه أيضا استخدام coroutines في Kotlin.

### البدء

1. تأكد من أن هذه الإضافة مفعّلة في مركز الإضافات في AutoJs6.
2. أنشئ ملف `.kt` في AutoJs6 (يمكن اختيار أي اسم للملف), واكتب صنف الدخول `Main` الذي ينفذ `AutoJsJvmEntry`; انظر المثال أدناه.
3. شغّل الملف كالمعتاد: تختار AutoJs6 هذه الإضافة تلقائيا لترجمته وتشغيله, ويظهر الإخراج في وحدة تحكم AutoJs6.

### الميزات الرئيسية

- **دون حاسوب**: يعمل المترجم على الهاتف, فلا حاجة إلى Android Studio أو أدوات أخرى.
- **عملية مستقلة**: تجري الترجمة والتنفيذ في عملية هذه الإضافة, وتنتهي العملية بعد كل تشغيل; ولا تؤثر الأخطاء في AutoJs6 أو السكربتات الأخرى.
- **ميزات AutoJs6**: يوفر `context` الإخراج إلى وحدة التحكم و toast والانتظار الذي يقطعه إيقاف السكربت وتشغيل التطبيقات.
- **coroutines**: تتوفر `runBlocking` و `async` و `delay` وغيرها من kotlinx.coroutines 1.11.0; وتنقطع coroutines عند إيقاف السكربت.
- **ذاكرة مؤقتة للترجمة**: إذا لم تتغير الشيفرة المصدرية, يعيد التشغيل التالي استخدام نتيجة الترجمة السابقة.
- **تحديد موضع الخطأ**: تظهر أخطاء الترجمة في وحدة التحكم مع السطر والعمود.

### الاستخدام في السكربتات

يجب أن يكون اسم صنف الدخول `Main` وأن ينفذ `AutoJsJvmEntry`:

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

عند استخدام coroutines انتظر انتهاء جميع المهام داخل `run` باستخدام `runBlocking`. يُكتب المقطع التالي داخل الدالة `run`, ويحتاج الملف إلى `import kotlinx.coroutines.*` في بدايته:

```kotlin
val total = runBlocking {
    val first = async(Dispatchers.Default) { (1..1000).sum() }
    val second = async(Dispatchers.Default) { (1001..2000).sum() }
    first.await() + second.await()
}
context.console().log("total = $total")
```

- لا يُدعم سوى ملف `.kt` واحد. والمكتبات المتاحة هي مكتبة Kotlin القياسية و kotlinx.coroutines وواجهات نظام Android; ولا يمكن استخدام ملفات مصدرية أخرى أو تبعيات Maven أو ملفات JAR أخرى.
- تنتهي عملية هذه الإضافة بمجرد عودة `run` ولا تستمر المهام في الخلفية, لذا انتظر coroutines داخل `run` ولا تستخدم `GlobalScope`. ولا يوجد في العملية خيط واجهة, لذا لا تتوفر `Dispatchers.Main`.
- يستمر كل تشغيل (بما في ذلك الترجمة) 30 ثانية كحد أقصى افتراضيا; وعند إيقاف السكربت تنقطع `sleep` و coroutines فورا.

### المتطلبات

- Android 8.0 أو أحدث و AutoJs6 6.8.0 أو أحدث.
- يجب أن تكون AutoJs6 وهذه الإضافة موقعتين بالتوقيع نفسه.
- لا تحتاج هذه الإضافة إلى أذونات إضافية.

### الأسئلة الشائعة

**يظهر `Unresolved reference` عند الترجمة**

السبب الأكثر شيوعا هو نقص import; فمثلا تحتاج coroutines إلى `import kotlinx.coroutines.*`. ولا توفر هذه الإضافة سوى مكتبة Kotlin القياسية و kotlinx.coroutines, لذا لا يمكن استخدام أصناف من مكتبات أخرى.

**يظهر `JVM_SOURCE_PROVIDER_BUSY` عند التشغيل**

لا تشغّل هذه الإضافة سوى سكربت Kotlin واحد في كل مرة. انتظر انتهاء السكربت السابق أو أوقفه أولا في AutoJs6, ثم شغّل مجددا.

**يظهر `JVM_SOURCE_TIMEOUT` عند التشغيل**

تجاوز التشغيل حده الزمني (30 ثانية افتراضيا, بما في ذلك الترجمة). قصّر مدة كل تشغيل, مثلا بتقسيم المهمة الكبيرة على عدة مرات تشغيل.

**يظهر `JVM_SOURCE_PROVIDER_DISABLED` أو `JVM_SOURCE_PROVIDER_UNTRUSTED` عند التشغيل**

الأول يعني أن هذه الإضافة متوقفة في مركز الإضافات, فأعد تفعيلها. والثاني يعني أن توقيعي هذه الإضافة و AutoJs6 مختلفان, فتأكد من أنهما من مصدر الإصدار نفسه.

جميع دوال `context` في [وثائق AutoJs6 > Kotlin Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/kotlinRuntime), ومعلومات أخرى في [صفحة المشروع](https://github.com/SuperMonster003/AutoJs6-Plugin-Kotlin-Runtime).
