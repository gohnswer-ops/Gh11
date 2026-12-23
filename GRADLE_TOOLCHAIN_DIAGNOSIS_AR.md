# تشخيص إعدادات بناء Ghost Caffee 7.7.6

هذه الحزمة مبنية على أرشيف 7.7.6 المرجعي، مع إضافة Workflow واضح يفرض Gradle 8.9 في GitHub Actions ويتحقق من الإصدار قبل تشغيل `:app:assembleDebug`.

## الإصدارات المثبتة
- Gradle: 8.9
- Android Gradle Plugin: 8.7.3
- Kotlin Android: 2.0.21
- Kotlin Compose Plugin: 2.0.21
- JDK: 17
- Compile SDK: 35
- Target SDK: 35
- Min SDK: 24

## سبب التعديل
كان أرشيف 7.7.6 المرجعي السابق يحتوي على `gradle-wrapper.properties` بإصدار 8.9، لكنه لم يتضمن Workflow داخل `.github/workflows` يفرض إصدار Gradle على بيئة CI. إذا كانت بيئة البناء تستخدم Gradle 9.3.1 مباشرة وتتجاوز إعدادات wrapper، فلن يكفي وجود `distributionUrl` وحده لتثبيت الإصدار المستخدم.

هذه الحزمة تضيف Workflow يستخدم `gradle/actions/setup-gradle` لتثبيت Gradle 8.9 صراحةً، ثم يتحقق منه قبل البناء. كما يرفع ملف APK كـ Artifact بعد نجاح البناء.

## حدود التحقق
تم التحقق من محتويات الأرشيف وإعدادات الملفات ساكنًا. لم يتم تشغيل GitHub Actions من هذا السياق، لذلك لا يُدّعى أن APK بُني بنجاح قبل تنفيذ Workflow فعليًا.
