### GET

```js
const inputRub = document.querySelector('#rub'),
    inputUsd = document.querySelector('#usd');

inputRub.addEventListener('input', () => {
    const request = new XMLHttpRequest();   //экземпляр запроса. Нет аргументов

    request.open('GET', 'http://localhost:8000/current');  
    request.setRequestHeader('Content-type', 'application/json; charset=utf-8');
    request.send() // отправляем запрос. 

    request.addEventListener('load', () => {
        if (request.status === 200) {
            const data = JSON.parse(request.response)
            inputUsd.value = (+inputRub.value / data.usd).toFixed(2)
        } else {
            inputUsd.value = 'Что-то пошло не так...'
        }
    })

    // или такой вариант
    request.addEventListener('readystatechange', () => {
        if (request.readyState === 4 && request.status == 200) {
            const data = JSON.parse(request.response)
            inputUsd.value = (+inputRub.value / data.usd).toFixed(2)
        } else {
            inputUsd.value = 'Что-то пошло не так...'
        }
    })
})
```

> собираем настройки для запроса ```request.open(method, URL, [async, user, password])```

- ```method``` – HTTP-метод. Обычно это ```"GET"``` или ```"POST"```. Если используем  ```GET```, то передавать данные в параметр данного метода не надо. Они передаются в составе URL. Если ```POST```, то данные необходимо передать в качестве параметра методу ```send()```. Кроме этого, перед вызовом данного метода необходимо установить заголовок ```Content-Type```, чтобы сервер знал в какой кодировке пришёл к нему запрос и смог его расшифровать.
- ```URL``` – URL, куда отправляется запрос: строка, может быть и объект URL.
- ```async``` - тип запроса: синхронный (false) или асинхронный (true)
- ```user```, ```password``` – логин и пароль для базовой HTTP-авторизации (если требуется).

```open```, вопреки своему названию, не открывает соединение. Он лишь конфигурирует запрос. 

```timeout``` время, кот. готовы ждать ответ ```request.timeout = 10000; // указывается в миллисекундах, т.е. 10 секунд```.  Если запрос не успевает выполниться в установленное время, то он прерывается, и происходит событие ```timeout```.

> свойства ответа

```
status - статус запроса (200, 404, 503)
statusText - текст. описание ответа от сервера (OK, Not Found)
repsonse - данные от сервера
readyState - текущ. состояние запроса (0 - UNSET, 1 - OPENED, 3 - LOADING, 4 - DONE)
```

```
UNSENT = 0; // исходное состояние
OPENED = 1; // вызван метод open
HEADERS_RECEIVED = 2; // получены заголовки ответа
LOADING = 3; // ответ в процессе передачи (данные частично получены)
DONE = 4; // запрос завершён
```

> события запроса

```
readystatechange - отслеживает статус готовности нашего запроса в данный момент. 
load - когда запрос полностью загрузился
```

Состояния объекта ```XMLHttpRequest``` меняются в таком порядке: ```0 → 1 → 2 → 3 → … → 3 → 4```. Состояние ```3``` повторяется каждый раз, когда получена часть данных.

```js
  if (xhr.readyState == 3) {
    // загрузка
  }
  if (xhr.readyState == 4) {
    // запрос завершён
  }
```
 



### ```POST```

```js
const forms = document.querySelectorAll('form');
const message = {
    loading: 'Загрузка',
    success: 'Спасибо! С вами свяжутся.',
    failure: 'Что-то пошло не так...'
}

forms.forEach(form => {
    postData(form)
})

function postData(form) {
    form.addEventListener('submit', (e) => {
        e.preventDefault();

        const statusMessage = document.createElement('div');
        statusMessage.classList.add('status');
        statusMessage.textContent = message.loading;
        form.append(statusMessage)

        const request = new XMLHttpRequest();
        request.open('POST', 'http://localhost:8000/server.php');
        //request.setRequestHeader('Content-type', 'multipart/form-data')
        request.setRequestHeader('Content-Type', 'application/json')

        const formData = new FormData(form);
        const object = {};
        formData.forEach((value, key) => {
            object[key] = value
        })

        const json = JSON.stringify(object)
        request.send(json);

        request.addEventListener('load', () => {
            if (request.status === 200) {
                console.log(request.response)
                statusMessage.textContent = message.success;
                form.reset();
            } else {
                statusMessage.textContent = message.failure;
            }
        })
    })
}
```




<details> 
<summary> пример кода Ajax </summary> 

```js
let xhr = new XMLHttpRequest();
xhr.open('GET', '/article/xmlhttprequest/example/load');
xhr.send();

// сработает после того, как мы получим ответ сервера
xhr.onload = function() {
  if (xhr.status != 200) { // анализируем HTTP-статус ответа
    alert(`Ошибка ${xhr.status}: ${xhr.statusText}`); 
  } else { // если всё прошло гладко
    alert(`Готово, получили ${xhr.response.length} байт`); 
  }
};

xhr.onprogress = function(event) {
  if (event.lengthComputable) {
    alert(`Получено ${event.loaded} из ${event.total} байт`);
  } else {
    alert(`Получено ${event.loaded} байт`); // если в ответе нет заголовка Content-Length
  }

};

xhr.onerror = function() {
  alert("Запрос не удался");
};
```
</details>

<details> 
<summary> Слушаем события на request c помощью события on </summary> 

Три наиболее используемых события:

- ```load``` – происходит, когда получен какой-либо ответ, включая ответы с HTTP-ошибкой, например 404.
- ```error``` – когда запрос не может быть выполнен, например, нет соединения или невалидный URL.
- ```progress``` – происходит периодически во время загрузки ответа, сообщает о прогрессе. 

```js
xhr.onload = function() {  // Когда ответ загрузился
  alert(`Загружено: ${xhr.status} ${xhr.response}`);
};

xhr.onerror = function() { // происходит, только когда запрос совсем не получилось выполнить
  alert(`Ошибка соединения`);
};

xhr.onprogress = function(event) { // запускается периодически
  // event.loaded - количество загруженных байт
  // event.lengthComputable = равно true, если сервер присылает заголовок Content-Length
  // event.total - количество байт всего (только если lengthComputable равно true)
  alert(`Загружено ${event.loaded} из ${event.total}`);
};
```
Получив и обработав ответ сервера, браузер генерирует событие ```onload```, в результате чего срабатывает ф-ия (в данном случае анонимная).

Ф-ия проверяет свойство объекта ```status```, чтобы убедиться в корректности ответа. 
```js
xhr.onload = function(){
if(xhr.status === 200) {
//code to process the results from the server
}
}
```
 
</details>


<details> 
<summary> загрузка XML с помощью Ajax </summary> 

```html
<!DOCTYPE html>
<html>
  <head>
  <meta charset="UTF-8">    <meta charset="UTF-8">
    <title>JavaScript и jQuery - Глава 8</title>
    <link rel="stylesheet" href="css/c08.css" />
  </head>
  <body>

    <header><h1>МОЗГОВОЙ ШТУРМ</h1></header>
    <h2>Штурм произойдет в городах:</h2>
    <section id="content"></section>

    <script src="js/data-xml.js"></script>

  </body>
</html>
```

```js
// ПРИМЕЧАНИЕ: Если вы запустите сценарий в автономном режиме,
// статус сервера не будет присвоен и пример выполнен не будет.
// Закомментируйте строки 9 и 35, если вы работаете в автономном режиме

var xhr = new XMLHttpRequest();        // Создаем объект XMLHttpRequest

xhr.onload = function() {              // Когда ответ загрузился
 // Следующая условная проверка не работает в автономном режиме - только на сервере
 // if (xhr.status === 200) {             // Если от сервера получен статус OK

  // ЭТА ЧАСТЬ ОТЛИЧАЕТСЯ, ПОСКОЛЬКУ ОНА ОБРАБАТЫВАЕТ XML, А НЕ HTML
  var response = xhr.responseXML;                      // Получаем XML с сервера
  var events = response.getElementsByTagName('event'); // Находим узлы event

  for (var i = 0; i < events.length; i++) {            // Перебираем их в цикле
    var container, image, location, city, newline;      // Объявляем переменные
    container = document.createElement('div');          // Создаем контейнер div
    container.className = 'event';                      // Добавляем атрибут class

    image = document.createElement('img');              // Добавляем изображения карты
    image.setAttribute('src', getNodeValue(events[i], 'map'));
    container.appendChild(image);

    location = document.createElement('p');             // Добавляем данные о местоположении
    city = document.createElement('b');
    newline = document.createElement('br');
    city.appendChild(document.createTextNode(getNodeValue(events[i], 'location')));
    location.appendChild(newline);
    location.insertBefore(city, newline);
    location.appendChild(document.createTextNode(getNodeValue(events[i], 'date')));
    container.appendChild(location);

    document.getElementById('content').appendChild(container);
  }
// }

  function getNodeValue(obj, tag) {                   // Получаем содержимое из XML
    return obj.getElementsByTagName(tag)[0].firstChild.nodeValue;
  }

 // ПОСЛЕДНЯЯ ЧАСТЬ ОСТАЕТСЯ ТАКОЙ ЖЕ, КАК И В ПРИМЕРЕ С HTML, НО ТЕПЕРЬ ЗАПРАШИВАЕТСЯ XML-ФАЙЛ
};

xhr.open('GET', 'data/data.xml', true);             // Подготавливаем запрос
xhr.send(null);                                     // Отправляем запрос
```

```xml
<?xml version="1.0" encoding="utf-8" ?>
<events>
  <event>
    <location>Москва, Россия</location>
    <date>1 июля</date>
    <map>img/map-ca.png</map>
  </event>
  <event>
    <location>Пекин, Китай</location>
    <date>15 июля</date>
    <map>img/map-tx.png</map>
  </event>
  <event>
    <location>Анкара, Турция</location>
    <date>30 июля</date>
    <map>img/map-ny.png</map>
  </event>
</events>
```

</details>