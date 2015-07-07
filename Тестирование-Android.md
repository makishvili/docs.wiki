
## Unit-тесты, запуск на локальной машине

[Дока](https://sites.google.com/a/android.com/tools/tech-docs/unit-testing-support) как настроить Unit-тестирование на локальной машине через `gradle`. При этом нужно использовать библиотеку mock-объектов [mockito.org](http://mockito.org/) для того чтобы задействовать внутренние классы Android. При таком тестировании все методы в SDK `android.jar` являются пустыми или выбрасывают `Exception` и если их не переопределить через `mock` то в тестах получим сообщение `"Method ... not mocked."`