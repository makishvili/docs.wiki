```bash
# Запуск shell
adb shell

# Установка приложений:
# -r - переустановка существующего приложения с сохранением всех данных (кэш, настройки и т.п.)
# -s - установка любого приложения сразу на SD-карту.
adb install -s -r myapp.apk
adb uninstall myapp.apk

# Слить загрузки (которые нс sdcard) на комп
adb pull /sdcard/download download

```

Можно посылать интенты через adb
```
adb shell 
am broadcast -a com.android.vending.INSTALL_REFERRER -n <your.package>/.<path.up.until.your.BroadcastReceiver> --es "referrer" "utm_source=test_source&utm_medium=test_medium&utm_term=test_term&utm_content=test_content&utm_campaign=test_name
```