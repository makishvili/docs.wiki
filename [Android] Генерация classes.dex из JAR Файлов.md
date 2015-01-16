```
dx --dex --output="classes.dex" "C:\Path\To\Library1.jar" "C:\Path\To\Library2.jar"
```
Утилита `dx` лежит в папке `ANDROID_HOME\build-tools\{version}\dx.bat`

'zipalign -f -v 4 my_application.apk my_zipaligned_application.apk'

Для анализа apk можно использовать: `aapt l -a name.apk` - это показывает список файлов, таблицу ресурсов и информацию в манифесте [aapt help](http://elinux.org/Android_aapt)

Посмотреть AndroidManifest.xml: 
`aapt dump xmltree SpareParts.apk AndroidManifest.xml`