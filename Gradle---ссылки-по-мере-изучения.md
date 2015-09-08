#### Основные первоисточники
* [Gradle Build Language Reference](https://docs.gradle.org/current/dsl/)
* [Android Gradle Plugin User Guide](http://tools.android.com/tech-docs/new-build-system/user-guide)

#### Поледзное
* [Переупаковка библиотеки с свой пакет - Gradle JarJar plugin](http://habrahabr.ru/company/tcsbank/blog/260707/)
* [Многомодульный Java-проект с Gradle. Шаг за шагом](http://habrahabr.ru/post/225189/)
* [Настройка Gradle в Android приложении с JUnit 4.1+](http://habrahabr.ru/sandbox/75152/)
* [Подробно о задачах Gradle](https://sohabr.net/post/167227/)


Т.к. файлы gradlew и gradlew.bat расположены в корневой папке проекта, запускать сборку приходится используя "../gradlew". Либо можно использовать [специальные скрипты](http://forums.gradle.org/gradle/topics/gradlew_scripts_in_gradle_bin_to_find_gradlew_scripts_upwards_within_project_space) (необходимо положить в папку прописанную в PATH) 

* Статья [Подробно о задачах Gradle](https://sohabr.net/post/167227/) - немного сложноватая


По поводу разных BuildConfig [тут](http://stackoverflow.com/questions/20176284/buildconfig-debug-always-false-when-building-library-projects-with-gradle)

