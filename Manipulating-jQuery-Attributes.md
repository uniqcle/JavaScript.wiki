HTML-атрибуты - это такие сущности, которые используются для установления различных характеристик HTML элементам.
- [Get Attribute](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Attributes#get-attribute)
- [Set/Update Attribute](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Attributes#setupdate-attribute)
- [Remove Attribute](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Attributes#remove-attribute)
- [Data-Attributes](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Attributes#data-attributes)

При строительстве DOM теги становятся объектами (узлами), а HTML-атрибуты - свойствами этих узлов.

В jQuery для выполнения действий над атрибутами имеется два метода.

- ```attr``` используется, когда вам нужно, **узнать значение** требуемого атрибута, **добавить** к нему новый атрибут или **изменить** текущее значение некоторого атрибута на новое.

- ```removeAttr``` применяется **для удаления определённого атрибута** у элемента или набора элементов.

### Get Attribute
Получает значение атрибута для первого элемента в наборе совпавших элементов. Чтобы получить значение для каждого элемента в отдельности, используйте методы, которые основаны на циклах ```.each()```, или ```.map()```.

```js
$(selector).attr( attributeName ) 
```

> С версии jQuery 1.6 метод .attr() возвращает undefined для таких атрибутов, которые не были установлены. 
```js
if ($('#image-logo').attr('title') === undefined) {
  // элемент не имеет атрибут title
```

<details> 
<summary> Получим значение атрибута href у элемента #search </summary> 

```html
<a id="search" href="https://yandex.ru">Яндекс</a>
...
<script>
// получим значение атрибута href у элемента #search
var href = $('#search').attr('href');
// выведем значение переменной href в консоль
console.log(href);

// Результат:
//  https://yandex.ru
</script>
```

</details>

### Set/Update Attribute
Устанавливает один или несколько атрибутов для набора выбранных элементов.
```js
$(selector).attr( attributeName, value ) /* установка значения одного атрибута */
$(selector).attr({ attributeName: value, /* установка значений нескольких атрибутов */
			        attributeName: value })
```

```js
$(document).ready(function(){
  $("button").click(function(){
    $("img").attr("width", "500");
  });
});
```
```js
$("#button5").click(function (e) {
    $("#div5 img").attr({ "width": "600", "height": "500", "src": "dog1.jpg" });
});
```

### Remove Attribute
Удаляет один или несколько атрибутов у выбранных элементов.
```js
.removeAttr( attributeName )
```
```js
$('a[rel]').removeAttr('rel');
// или
$('a[rel]').attr('rel', null);
```

### Data-Attributes
В HTML5 к любому элементу документа можно добавить пользовательские атрибуты. Назначение данных атрибутов веб-разработчик определяет самостоятельно, но в большинстве случаев они предназначены для хранения некоторой информации, которую затем можно использовать в скриптах JavaScript. Пользовательские атрибуты всегда начинаются с ```data-*```

```js
<div data-role="Молочные продукты" data-name="Молоко" data-present="true" data-options='{"volume":"1 литр","price":"80 руб."}'></div>
<!-- 
Элемент, имеющий следующие атрибуты data:
  data-role - Молочные продукты;
  data-name - Молоко;
  data-present - true;
  data-options - {"volume":"1 литр","price":"80 руб."}
-->
```
#### Работа с data-атрибутами посредством методов attr и removeAttr

```js
// получить значение атрибута data у первого элемента текущего набора
$('селектор').attr('data-*');

// добавить или изменить значение атрибута data у всех выбранных элементов
$('селектор').attr('data-*','значение');

// удалить значение атрибута data у всех найденных элементов
1 способ - с помощью attr
$('селектор').attr('data-*',null);
2 способ - с помощью removeAttr
$('селектор').removeAttr('data-*');
```