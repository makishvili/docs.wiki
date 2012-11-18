Устанавливал на CentOS в виртуалку, мануал [отсюда](http://stuff.blat.co.za/2011/06/03/installing-node-js-on-centos-5-5/)

Для Windows установил инсталятором с официального [сайта](http://nodejs.org/download/), который ложит его в папку `C:\Program Files\nodejs\`

#### Первый запуска (под Windows):

Создать файл `example.js` со следующим содержанием

```js
var http = require('http');

http.createServer(function (request, response) {
  response.writeHead(200, {'Content-Type': 'text/plain'});
  response.end('Hello World\n');
}).listen(8124);

console.log('Server running at http://127.0.0.1:8124/');
```

и потом запустить из командной строки:
```
node example.js
```
Открыть браузер http://127.0.0.1:8124/, должно появится `Hello World`


#### Дальше читаю 

* [Запуск нескольких node.js сайтов на одном сервере](http://habrahabr.ru/post/139433/)
