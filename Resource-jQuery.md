### Подключение jQuery

#### С помощью элемента ```script```
В конце HTML документа до закрывающего тега ```head```, но перед другими библиотеками, которые её используют.
```js
<script src=".../jquery-min.js"></script>
```
#### Используя Google CDN или другие CDN сервера
```js
// jQuery v3.4.1 
<script src="https://code.jquery.com/jquery-3.4.1.min.js"></script>
```
#### В Битриксе
```javascript
CJSCore::Init(array('ajax', 'jquery')); //из ядра
$this->addExternalJS("http://ajax.googleapis.com/ajax/libs/jquery/1.3.2/jquery.min.js"); //сторонним js
```