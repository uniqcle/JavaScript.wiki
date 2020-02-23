- [jQuery.each()](https://github.com/uniqcle/JavaScript/wiki/each#jqueryeach)
- [break ```return false```](https://github.com/uniqcle/JavaScript/wiki/each#break-return-false)
- [continue ```return```](https://github.com/uniqcle/JavaScript/wiki/each#continue-return)
- [Method ```.each()```](https://github.com/uniqcle/JavaScript/wiki/each#method-each)

В библиотеке jQuery имеются 2 разные сущности с названием each.

- ```jQuery.each()``` - универсальная функция jQuery с помощью которой можно осуществить перебор элементов массива или объекта.
- ```.each()``` - метод, который применяется к набору элементов для организации цикла по ним.
### jQuery.each()
```js
// array или object - массив или объект, элементы или свойства которого необходимо перебрать
// callback - функция, которая будет выполнена для каждого элемента массива или свойства объекта
$.each(array или object,callback);
```

```js
$.each($('.productDescription'), function(index, value) {
  console.log(index + ':' + $(value).text());
});
```
> функция ```each``` используется для перебора массива. Функция имеет 2 обязательных параметра. Первый параметр - это сущность (массив или объект), элементы (свойства) которой необходимо перебрать. В данном случае - это массив ```arr```. Второй параметр - это функция обратного вызова, которая будет выполнена для каждого элемента (в данном случае) массива. Она имеет 2 параметра, которые доступны внутри неё посредством соответствующих переменных. Первый параметр - это порядковый номер элемента (отсчёт выполняется с 0). Второй параметр - это значение текущего элемента массива.

<details> 
<summary>  Переберор всех элементов массива </summary> 

```js
// массив, состоящий из 3 строк
var arr = ['Автомобиль','Грузовик','Автобус'];

// переберём массив arr
$.each(arr,function(index,value){

  // действия, которые будут выполняться для каждого элемента массива
  // index - это текущий индекс элемента массива (число)
  // value - это значение текущего элемента массива
  
  //выведем индекс и значение массива в консоль
  console.log('Индекс: ' + index + '; Значение: ' + value);

});

/*
Результат (в консоли):
Индекс: 0; Значение: Автомобиль
Индекс: 1; Значение: Грузовик
Индекс: 2; Значение: Автобус
*/
```

</details>

<details> 
<summary>  Перебор всех свойств объекта </summary> 

```js
// объект smartphone, имеющий 5 свойств
var smartphone = {
  "name": "LG G5 se",
  "year": "2016",
  "screen-size": "5.3",
  "screen-resolution": "2560 x 1440",
  "os" : "Android 6.0 (Marshmallow)"
};

// переберём объект smartphone
$.each(smartphone, function( key, value ) {

  // действия, которые будут выполняться для каждого свойства объекта
  // key - текущее имя свойства массива
  // value - значение текущего свойства объекта
 
  // выведем имя свойства и его значение в консоль
  console.log( 'Свойство: ' +key + '; Значение: ' + value );

});

/*
Результат (в консоли):
Свойство: name; Значение: LG G5 se
Свойство: year; Значение: 2016
Свойство: screen-size; Значение: 5.3
Свойство: screen-resolution; Значение: 2560 x 1440
Свойство: os; Значение: Android 6.0 (Marshmallow)
*/
```

</details>

<details> 
<summary> Перебор более сложный (вложенные each) </summary> 

```js
// объект, состоящий из 2 свойств. Каждое свойство этого объект имеет в качестве значения массив, элементами которого являются тоже объекты
var articles = {
  "Bootstrap": [
    {"id":"1", "title":"Введение"},
    {"id":"2", "title":"Как установить"},
    {"id":"3", "title":"Сетка"}
  ],
  "JavaScript": [
    {"id":"4", "title":"Основы"},
    {"id":"5", "title":"Выборка элементов"}
  ]  
};

$.each(articles,function(key,data) {
  console.log('Раздел: ' + key);
  $.each(data, function(index,value) {
    console.log('Статья: id = ' + value['id'] + '; Название = '+ value['title']);
  });
});

/*
Результат:
Раздел: Bootstrap
Статья: id = 1; Название = Введение
Статья: id = 2; Название = Как установить
Статья: id = 3; Название = Сетка
Раздел: JavaScript
Статья: id = 4; Название = Основы
Статья: id = 5; Название = Выборка элементов
*/
```

</details>

<details> 
<summary> Еще перебор более сложный (вложенные each) </summary> 

```js
const colors = [
  { 'red': '#f00' },
  { 'green': '#0f0' },
  { 'blue': '#00f' }
];

$.each(colors, function() {
  $.each(this, function(name, value) {
    console.log(`${name} = ${value}`);
  });
});
```

</details>

### break ```return false```

Прерывание (break) цикла each осуществляется с помощью оператора return, который должен возвращать значение false.

<details> 
<summary> Прервём выполнение цикла each после того как найдём в массиве arr число 7 </summary> 

```js
// массив, состоящий из 5 чисел
var arr = [5, 4, 7, 17, 19];

// число, которое необходимо найти
var find = 7;

// переберём массив arr
$.each(arr, function (index, value) {
  // если необходимое число найдено, то..
  if (value === find) {
    // вывести его в консоль
    console.log('Ура! Число ' + find + ' найдено! Данное число имеет индекс: ' + index);
    // прервать выполнение цикла
    return false;
  } else {
  // иначе вывести в консоль текущее число
  console.log('Текущее число: ' + value);
  }
});

/* Результат (в консоли):
Текущее число: 5
Текущее число: 4
Ура! Число 7 найдено! Данное число имеет индекс: 2
*/
```

</details>

### continue ```return```

В ```each``` прерывание выполнения текущей итерации и переход к следующей осуществляется с помощью оператора ```return```, который должен иметь значение отличное от ```false```.

<details> 
<summary> return </summary> 

```js
// массив, состоящий из чисел
var arr = [3, 5, 4, 9, 17, 19, 30, 35, 40];

// массив, который должен содержать все элементы массива arr, кроме чётных чисел
var newarr = [];

// переберём массив arr
$.each(arr, function (index, value) {

  // если элемент чётный, то пропустим его
  if (value % 2 === 0) {
    // прервём выполнение текущей итерации и перейдём к следующей
    return;
  }
  // добавить в массив newarr значение value
  newarr.push(value);

});

console.log('Исходный массив (arr): ' + arr.join());
console.log('Результирующий массив (newarr): ' + newarr.join());

/* Результат (в консоли):
Исходный массив (arr): 3,5,4,9,17,19,30,35,40
Результирующий массив (newarr): 3,5,9,17,19,35
*/
```

</details>

### Method ```.each()```

```js
$('div').each(function (index, element) {
  ...
  });
```
```js
$('.productDescription').each(function() {
  console.log($(this).text());
});
```

<details> 
<summary> Переберём элементы div</summary> 

```js
<div id="id1"></div>
<div id="id2">
  <p></p>
  <hr>
  <p></p>
  <div id="id3"></div>
</div>

<script>
// после загрузки DOM страницы выполнить
$(function(){

  // перебрать элементы div на странице
  $('div').each(function (index, element) {
    // index (число) - текущий индекс итерации (цикла)
      // данное значение является числом
      // начинается отсчёт с 0 и заканчивается количеству элементов в текущем наборе минус 1
    // element - содержит DOM-ссылку на текущий элемент

    console.log('Индекс элемента div: ' + index + '; id элемента = ' + $(element).attr('id')); 
  });

});

// Результат:
  // Индекс элемента div: 0; id элемента = id1
  // Индекс элемента div: 1; id элемента = id2
  // Индекс элемента div: 2; id элемента = id3

</script>
```

</details>

<details> 
<summary> Выведем в консоль значение атрибута href для всех элементов а на странице </summary> 

```js
$('a').each(function() {
  console.log($(this).attr('href'));
});
```

</details>

<details> 
<summary> Выведем в консоль все внешние ссылки, расположенные на странице </summary> 

```js
$('a').each(function() {
  var link = $(this).attr('href');
  if ((link.indexOf('http://') == 0) || (link.indexOf('https://') == 0)) {
    console.log('href ссылки = ' + link);
  }
});

// Если на странице расположены следующие ссылки:
  // <a href="https://www.yandex.ru/">Яндекс</a>
  // <a href="post/2898">Как работает JavaScript?</a>
  // <a href="http://getbootstrap.com/">Bootstrap</a>
// То в консоли увидим следующий результат:
  // https://www.yandex.ru/
  // http://getbootstrap.com/
```

</details>

<details> 
<summary> Переберём все элементы на странице</summary> 

```js
<script>
$('*').each(function() {
  console.log(this);
});
</script>
```

</details>

<details> 
<summary> Выведем значение всех элементов input на странице </summary> 

```js
$('input').each(function() {
  console.log($(this).val());
});
```

</details>

<details> 
<summary> Ппереберём все дочерние элементы, расположенные в ul с id="myList" (each children).</summary> 

```js
<!-- HTML список -->
<ul id="myList">
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>

<script>
$('ul#myList').children().each(function(){
  console.log($(this).text());
});

// Результат:
//   HTML
//   CSS
//   JavaScript
</script>
```

</details>

<details> 
<summary> Определить последний индекс (элемент) в методе jQuery each </summary> 

```js
// выбираем элементы 
var myList =  $('ul li');
// определяем количество элементом в выборке
var total = myList.length;
// осуществляем перебор выбранных элементов
myList.each(function(index) {
  if (index === total - 1) {
    // это последний элемент в выборке
  }
});
```

</details>

<details> 
<summary> Перебрать все картинки нашей страницы </summary> 

```js
// добавить красную 1px рамку тем из них, 
// у которых в атрибуте title встречается буква "т",
// а высота больше 50, но меньше 100.*/
$('img[title*=т]').each(function(){
    if($(this).height() > 50){
        $(this).css({'border': '5px solid red'});
    }
});
```

</details>