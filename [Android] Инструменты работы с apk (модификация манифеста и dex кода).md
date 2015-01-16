## Инструменты

##### Утилита `dx` - генерация classes.dex из JAR Файлов
Лежит в папке `ANDROID_HOME\build-tools\{version}\dx.bat`

Пример:
```
dx --dex --output="classes.dex" "C:\Path\To\Library1.jar" "C:\Path\To\Library2.jar"
```
##### Утилита zipalign для выравнивания apk
```
'zipalign -f -v 4 my_application.apk my_zipaligned_application.apk'
```
#### Утилита aapt для анализа apk

Для анализа apk можно использовать: `aapt l -a name.apk` - это показывает список файлов, таблицу ресурсов и информацию в манифесте [aapt help](http://elinux.org/Android_aapt)

Посмотреть AndroidManifest.xml: 
`aapt dump xmltree SpareParts.apk AndroidManifest.xml`

[Ветка на stackoverflow.com - How to parse the AndroidManifest.xml file inside an .apk package](http://stackoverflow.com/questions/2097813/how-to-parse-the-androidmanifest-xml-file-inside-an-apk-package)

Проект на GitHub https://github.com/xiaxiaocao/apk-parser
A pure java apk parser, to read encoded xml file and get apk infos.

#### Модификация AndroidManifest.xml программно (на Java)
Задача: модифицировать AndroidManifest.xml в существующем apk-файле
Решение: Использовать из [soot-infoflow-android](https://github.com/secure-software-engineering/soot-infoflow-android/wiki) инструмента для динамического анализа Android приложений [FlowDroid](http://sseblog.ec-spride.de/tools/flowdroid/). В `soot-infoflow-android` При помощи класса [`ProcessManifest`](https://ssebuild.cased.de/nightly/soot-infoflow-android/javadoc/index.html?soot/jimple/infoflow/android/axml/AXmlHandler.html) можно программно читать и изменять данные манифеста.

## Модификация dex-кода на лету
[Ветка на stackoverflow.com - Ветка на stackoverflow.com](http://stackoverflow.com/questions/12984473/automatic-transformation-of-androids-dex-code)

* [smali/baksmali](https://code.google.com/p/smali/)
* [Dalvik-Baksmali](https://github.com/tylertreat/Dalvik-Baksmali) Android library for disassembling DEX files using baksmali.
* [apk-parser](https://github.com/xiaxiaocao/apk-parser)
* поиск в Google по запросу [AndroidXMLDecompress](https://www.google.ru/search?client=opera&q=AndroidXMLDecompress&oe=utf-8&channel=suggest&gws_rd=ssl&hl=ru&sa=X&&as_q&nfpr=1&spell)
* [Блог Виктора Деревянко](http://derevyanko.blogspot.ru/2010/10/android.html)
* [Сбор статистики в приложении на Android (Деревянко)](http://derevyanko.blogspot.ru/2011/07/android.html)
* [Android Binary XML Spec](https://justanapplication.wordpress.com/category/android/android-binary-xml/)
* [apk-extractor Android Application (.apk) file extractor and Parser for Android Binary XML](http://code.google.com/p/apk-extractor/)