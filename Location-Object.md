location – объект, который отвечает за адресную строку браузера. Данный объект содержит свойства и методы, которые позволяют: получить текущий адрес страницы браузера, перейти по указанному URL, перезагрузить страницу и т.п.

### Свойства

| Свойство  |     Значение    |   
|----------|:-------------:|  
| hash | Возвращает часть URL содержащую якори. |
| host | Возвращает часть URL содержащую название домена сайта. |
| href | Возвращает URL целиком. |
| pathname | Возвращает часть URL содержащую путь к загруженному документу. |
| protocol | Возвращает часть URL содержащую название протокола. |
| search | Возвращает часть URL содержащую передаваемые запросы. |

### Методы

| Метод  |     Значение    |   
|----------|:-------------:|  
| assign()	| Загружает новый документ в том же окне браузера. |
| reload()	| Загружает документ заново. |
| replace()	| Заменяет текущий документ на документ, расположенный по адресу, переданному методу в качестве аргумента. Отличие от метода assign() заключается в том, что после использования replace() текущая страница удаляется из истории посещения текущего окна, это значит что пользователь не сможет вернуться на нее нажав кнопку назад в браузере. |

```js
var url = document.createElement('a');
url.href = 'https://developer.mozilla.org/en-US/search?q=URL#search-results-close-container';
console.log(url.href);      // https://developer.mozilla.org/en-US/search?q=URL#search-results-close-container
console.log(url.protocol);  // https:
console.log(url.host);      // developer.mozilla.org
console.log(url.hostname);  // developer.mozilla.org
console.log(url.port);      // (пустой - https подразумевает порт 443)
console.log(url.pathname);  // /en-US/search
console.log(url.search);    // ?q=URL
console.log(url.hash);      // #search-results-close-container
console.log(url.origin);    // https://developer.mozilla.org
```

### ```URLSearchParams```

```URLSearchParams``` — это класс, предоставляющий удобное API для формирования строки поисковых параметров, которую потом можно использовать для формирования полного адреса.

```js
// Получаем id из адресной строки
const paramsFromUrl = new URLSearchParams(location.search)
const id = parseInt(paramsFromUrl.get('id'));
```