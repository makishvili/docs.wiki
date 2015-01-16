```
dx --dex --output="classes.dex" "C:\Path\To\Library1.jar" "C:\Path\To\Library2.jar"
```
Утилита `dx` лежит в папке `ANDROID_HOME\build-tools\{version}\dx.bat`

'zipalign -f -v 4 my_application.apk my_zipaligned_application.apk'

Для анализа apk можно использовать: `aapt l -a name.apk` - это показывает список файлов, таблицу ресурсов и информацию в манифесте [aapt help](http://elinux.org/Android_aapt)

Посмотреть AndroidManifest.xml: 
`aapt dump xmltree SpareParts.apk AndroidManifest.xml`

[Ветка на stackoverflow.com - How to parse the AndroidManifest.xml file inside an .apk package](http://stackoverflow.com/questions/2097813/how-to-parse-the-androidmanifest-xml-file-inside-an-apk-package)

Проект на GitHub https://github.com/xiaxiaocao/apk-parser
A pure java apk parser, to read encoded xml file and get apk infos.
