<h1 dir="ltr" align="right">Qareeb | قريب</h1>

<div dir="rtl" align="right">

<p dir="rtl" align="right"><strong>العربية</strong> · <a href="README.en.md">English</a> · <a href="README.es.md">Español</a></p>

<p dir="rtl" align="right">تذكيرات عند الوصول إلى مكان أو المرور بالقرب منه. حدّد نقطة على الخريطة، اكتب رسالتك واختر المسافة والتكرار.</p>

<p dir="rtl" align="right"><a href="Qareeb-2.3.apk?raw=true">تحميل نسخة أندرويد 2.3</a> · أندرويد 13 فأحدث · العربية والإنجليزية والإسبانية</p>

<h2 dir="rtl" align="right">الاستخدام</h2>

<ol dir="rtl" align="right">
  <li dir="rtl">اسمح بالإشعارات والموقع الدقيق، ثم اختر «السماح طوال الوقت» لتنبيهات الخلفية.</li>
  <li dir="rtl">ابحث عن المكان أو الصق إحداثياته أو اضغط على الخريطة. اختر مسافة من 150 مترًا إلى 5 كم.</li>
  <li dir="rtl">اختر «مرة واحدة» أو «كل زيارة» ثم احفظ التذكير. يتيح زر تجربة الإشعار سماع نغمة «العودة».</li>
  <li dir="rtl">للمرور السريع شغّل وضع القيادة قبل الانطلاق وأوقفه عند الوصول. يستهلك هذا الوضع طاقة إضافية. قد تتأخر تنبيهات الموقع أو تفوت عند المرور السريع.</li>
</ol>

<h2 dir="rtl" align="right">البناء</h2>

<p dir="rtl" align="right">حمّل <a href="Qareeb-2.3-Source.zip?raw=true">الكود المصدري</a> وفك الضغط عنه. افتح مجلد Qareeb في <span dir="ltr">Android Studio</span> مع <span dir="ltr">JDK 17</span> و<span dir="ltr">Android SDK 35</span> و<span dir="ltr">Gradle 8.9</span> مثبت محليًا. شغّل الأمر التالي لبناء نسخة تجريبية.</p>

<div dir="ltr" align="left">

```sh
gradle :app:assembleDebug
```

</div>

<p dir="rtl" align="right">اسم الحزمة <code dir="ltr">om.qareeb.places</code>. يتطلب تحديث النسخة المثبتة توقيع الإصدار الأصلي. احتفظ بمفتاح التوقيع خارج المستودع.</p>

<h2 dir="rtl" align="right">البيانات والخدمات</h2>

<p dir="rtl" align="right">تُحفظ التذكيرات على الجهاز. يستخدم البحث <span dir="ltr">Android Geocoder</span> وPhoton مع مركز الخريطة، وتُحمّل الخرائط عبر الإنترنت من OpenStreetMap و<span dir="ltr">Esri World Imagery</span>. يفتح خيار <span dir="ltr">Google Maps</span> بحثًا خارجيًا.</p>

<p dir="rtl" align="right">تتضمن ملفات التطبيق Leaflet وخط <span dir="ltr">Readex Pro</span> مع ملفي الترخيص داخل مجلد assets.</p>

<p dir="rtl" align="right">صُنع بِحُب من عُمان 💜</p>

</div>
