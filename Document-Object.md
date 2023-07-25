```js
const width = box.clientWidth;
const height = box.clientHeight;

const width = box.offsetWidth;
const height = box.offsetHeight;

const width = box.scrollWidth;
const height = box.scrollHeight;

btn.addEventListener('click', function () {
    //box.style.height = box.scrollHeight + 'px';
    console.log(box.scrollTop)
    console.log(box.getBoundingClientRect()) // получение координат

// получаем все измененные стили
const style = window.getComputedStyle(box)
console.log(style)

console.log(document.documentElement.scrollTop)
```

![sadfsdafs](https://disk.yandex.ru/i/szLiDyE_-Uo_Fg)

### Свойства

| Свойство  |     Значение    |   
|----------|:-------------:|  
| anchors	| Возвращает массив содержащий все закладки имеющиеся на странице. |
| cookie	| Возвращает cookie связанные с данным документом. |
| document.doctype	| Позволяет узнать doctype документа. |
| domain	| Возвращает доменное имя сервера, на котором размещается данный документ. |
| forms	| Возвращает массив содержащий все формы имеющиеся на странице. |
| images	| Возвращает массив содержащий все картинки имеющиеся на странице. |
| document.lastModified	| Позволяет узнать когда последний раз был модифицирован документ. |
| links	| Возвращает массив содержащий все ссылки имеющиеся на странице. |
| document.readyState	| Позволяет узнать статус загрузки документа. |
| title	| Устанавливает или возвращает заголовок документа. |
| URL	| Возвращает текущий URL. |

### Методы

| Метод  |     Значение    |   
|----------|:-------------:|  
| createElement	| Создает элемент. |
| getElementById	| Позволяет обратиться к элементу с указанным id. |
| getElementsByName	| Позволяет обратиться ко всем элементам на странице с указанным именем. |
| getElementsByTagName	| Позволяет обратиться ко всем указанным тэгам на странице. |
| getElementsByClassName()	| Возвращает коллекцию элементов, соответствующих указанному классу. |
| querySelector()	| Возвращает первый элемент, совпавший с одним из указанных селекторов. |
| querySelectorAll()	| Возвращает массив элементов, соответствующих указанным селекторам. |
| addEventListener()	| Позволяет установить обработчик события для документа. |
| removeEventListener()	| Удаляет обработчик события, который был установлен с помощью метода addEventListener(). |
| write	| Выводит переданный текст на страницу. |

**Использование объекта document**

```js
// Создаем переменную msg для хранения сообщения, отображаемого на сайте
// Определяем название (заголовок) документа и помещаем соответствующее значение в переменную msg
var msg = '<p><b>заголовок страницы: </b>' + document.title + '<br />';
// Определяем URL-адрес документа и помещаем соответствующее значение в переменную msg
msg += '<b>адрес страницы: </b>' + document.URL + '<br />';
// Определяем дату последнего изменения документа и помещаем соответствующее значение в переменную msg
msg += '<b>дата изменения: </b>' + document.lastModified + '</p>';

// Создаем переменную el для записи элемента с идентификатором footer
var el = document.getElementById('footer');
// Записываем сообщение в элемент
el.innerHTML = msg;
```