- [Properties](https://github.com/uniqcle/JavaScript/wiki/DOM-Props-&-Attributes#properties) 
- [Get & Set Props](https://github.com/uniqcle/JavaScript/wiki/DOM-Props-&-Attributes#get-and-set-props)
- [```.classList```](https://github.com/uniqcle/JavaScript/wiki/DOM-Props-&-Attributes#classlist-property) ```.add()```, ```.remove()```, ```.contains()```, ```.toggle()```, 
- [```.style```](https://github.com/uniqcle/JavaScript/wiki/DOM-Props-&-Attributes#style-property) ```.color```, ```.backgroundColor```, .., ```.cssText```
- [Attribute methods](https://github.com/uniqcle/JavaScript/wiki/DOM-Props-&-Attributes#attribute-methods) ```.hasAttribute()```, ```.getAttribute()```, ```.setAttribute()```, ```.removeAttribute()```
- [Examples](https://github.com/uniqcle/JavaScript/wiki/DOM-Props-&-Attributes#examples)

### Properties
Когда браузер запрашивает некоторую страницу, он получает её исходный HTML-код. После этого он парсит этот код и строит на его основании DOM. Во время этого процесса HTML-атрибуты элементов переводятся в соответствующие DOM-свойства.

Например, браузер, при чтении следующей HTML-строчки кода, создаст для этого элемента следующие DOM-свойства: ```id```, ```className```, ```src``` и ```alt```.

```html
<img id="brand" class="brand" src="logo.png" alt="логотип сайта">
```
```js
// получим элемент
var brandImg = document.querySelector('#brand');

// выведем в консоль значения DOM-свойств элемента
console.log(brandImg.id); // "brand"
console.log(brandImg.className); // "brand"
console.log(brandImg.src); // "logo.png"
console.log(brandImg.alt); // "логотип сайта"
```
> Некоторые названия DOM-свойств не соответствуют именам атрибутов. Одним из таких является атрибут ```class```. Данному атрибуту соответствует DOM-свойство ```className```. Данное отличие связано с тем, что ```class``` является ключевым словом в JavaScript, оно зарезервировано и не может использоваться.

> Атрибут может иметь одно значение, а DOM-свойство, созданное на его основе – другое. Значение атрибута – это всегда строка, а значение DOM-свойства – определённый тип данных (не обязательно строка). 

Например, ```checked```
```html
<input type="checkbox" checked>
```
Значение HTML-атрибута ```checked``` в данном случае – это пустая строка. Но, свойство, соответствующее данному атрибуту в DOM, будет иметь значение ```true```. 

Т.к. по правилам стандарта для установления ```true``` достаточно лишь упоминание этого атрибута в HTML-коде и при этом не важно какое он будет иметь значение.
```html
<input type="checkbox">
```
При этом даже если мы в HTML-коде не укажем атрибут ```checked``` для элемента ```input``` с типом ```checkbox```, то для него в DOM всё равно будет создано свойство ```checked```, но оно будет равно ```false```.

### Get and Set Props
Работа со свойствами элементов в JavaScript осуществляется как со свойствами объектов, для этого нужно сначала получить элемент.
```html
<div id="alert" class="alert alert-info" title="Текст подсказки...">
  Текст информационного сообщения...
</div>

<script>
  var alert = document.querySelector('#alert'); // получим элемент
</script>
```
Чтение значений DOM-свойств
```js
// получим значение DOM свойства id
var alertId = alert.id; // "alert"
// получим значение DOM свойства className
var alertClass = alert.className; // "alert alert-info" 
// получим значение DOM свойства title
var alertId = alert.title; // "Текст подсказки..."
```
Изменение значений DOM-свойств
```js
// для изменения значения DOM свойству, ему нужно просто присвоить новое значение
alert.title = "Новый текст подсказки"; // присвоим DOM-свойству title элемента новое значение
// или так (т.к. обращение к этому свойству мы уже сохранили в переменную alertId)
alertId = "Новый текст подсказки";
// или так (т.к. обращение к этому свойству мы уже сохранили в переменную alertId)
alert.className = "alert alert-warning";
```
Добавление DOM-свойств
```js
alert.lang = "ru"; // установим свойству lang значение равное "ru"
alert.dir = "ltr"; // установим свойство dir значение равное "ltr"
```
### ```.classList``` property
Свойство ```classList``` представляет собой специальный объект ```DOMTokenList```, который содержит методы для выполнения различных операций над классами элемента.
- ```.add( className1[,className2,...] )``` - добавляет один или несколько указанных классов к элементу. Если у элемента уже есть данный класс, то он к нему добавлен не будет.
- ```.remove( className1[,className2,... ] )``` - удаляет один или несколько указанных классов у элемента. Если у элемента нет класса, который вы хотите удалить, то никаких действий произведено не будет.
- ```.contains( className )``` – проверяет наличие класса у элемента; в качестве ответа возвращает ```true``` или ```false```.
- ```.toggle( className [,flag] )``` - переключает указанное имя класса у элемента, т.е. если у элемента есть данный класс, то убирает его; в противном случае добавляет. Второй параметр ```(flag)``` необязательный. По умолчанию он имеет значение ```undefined```. Если ему установить значение ```true``` или ```false```, то он будет работать как метод ```add``` или ```remove```, т.е. либо добавлять класс к элементу, либо удалять его у него.

```js
// переключим класс hidden-xs у элемента, т.е. если он есть он у элемента, то удалим его; а если данного класса нет, то добавим его к нему
sideBar.classList.toogle("hidden-xs");
// добавим три дополнительных класса к элементу
sideBar.classList.add('col-xs-6','col-sm-4','col-md-3');
// удалим класс hidden-xs у элемента
sideBar.classList.remove('hidden-xs');
// проверим есть ли класс hidden-lg у элемента и если есть, то добавим к нему ещё один hidden-md
if (sideBar.classList.contains('hidden-lg') {
  myID.classList.add('hidden-md');
}
```
> Объект ```classList``` является псевдомассивом, т.е. его можно перебрать как массив.

### ```.style``` property
У каждого элемента есть свойство ```.style```, с помощь которого мы можем управлять стилями элемента. 

#### Добавление стиля

Имена свойств объекта ```style``` обычно совпадают с названиями CSS-свойств. Исключение составляют только те CSS-свойства, в которых используется дефис. 

Например, ```background-color```. В этом случае дефис и следующая за ним буква заменяется на прописную, как ```backgroundColor```. 

А, например, CSS-свойство с браузерным префиксом ```-webkit-border-radius``` - как ```WebkitBorderRadius```.
```js
<div class="square">Квадрат</div>

<script>
var square = document.querySelector('.square');
square.style.width = '170px';
square.style.height = '170px';
square.backgroundColor = 'green';
</script>
```

#### Удаление стиля

Просто присвоить пустую строку. 
```js
document.body.style.backgroundColor = '';
```
```js
<p id="introtext" style="font-weigth: bold;">...</p>
<p>...</p>
<p>...</p>

<script>
// установим элементу с id = "introtext" с использованием style красный цвет текста 
document.querySelector('#introtext').style.color = 'red';

// установим всем элементам p на странице с использованием style зелёный цвет текста
var paragraphs = document.querySelectorAll("p");
for (var i = 0, length = paragraphs.length; i < length; i++) { 
  paragraphs[i].style.backgroundColor = 'green';
}

// выведем в консоль все CSS свойства элемента с идентификатором "introtext"
var styleElem = document.querySelector('#introtext').style;
for (var i = 0, length = styleElem.length; i < length; i++) { 
  console.log(styleElem[i]);
}
</script>
```
#### ```cssText```

```.style.cssText = ""``` Установка стилей с помощью строки, состоящей из набора стилей, разделённых между собой с помощью точки с запятой. Т.е. выполняется это аналогично тому, как мы устанавливаем стили в HTML-атрибуте ```style```
```js
<p class="intro">...</p>

<script>
//получим элементы с классом intro
var intro = document.querySelectorAll("intro");

//установим "font-size:40px; color:blue;" всем элементам в коллекции, содержащейся в intro
for (var i = 0, length = intro.length; i < length; i++) {
  intro[i].style.cssText = "font-size:40px; color:blue;";
}
</script>
```
> При установке это свойство удаляет все стили, которые есть у элемента. Т.е. те, которые мы установили ему с помощью атрибута style и в соответствующем ему DOM-свойстве.

Выполнить операцию, аналогичную той которую выполняет свойство ```.style.cssText```, можно ещё через метод ```.setAttribute()```.
```js
<p class="info">...</p>

<script>
//получим первый элемент с классом intro
var info = document.querySelector("info");

//установим ему стиль "margin: 10px; padding: 10px; border: 1px solid green;"
info.setAttribute('style', 'margin: 10px; padding: 10px; border: 1px solid green;');
</script>
```

### Attribute methods
Атрибуты изначально задаются в HTML-коде. Они хоть и связаны, некоторым образом, со свойствами, но это не одно и тоже. В большинстве случаев следует работать именно со свойствами, а к атрибутам обращаться только тогда, когда это действительно нужно.
#### Методы работы с атрибутами.

 - ```.hasAttribute('имя_атрибута')``` – проверяет наличие указанного атрибута у элемента. Если проверяемый атрибут есть у элемента, то данный метод возвращает ```true```, в противном случае - ```false```.
 - ```.getAttribute('имя_атрибута')``` – получает значение атрибута. Если указанного атрибута нет у элемента, то данный метод возвращает пустую строку ```("")``` или ```null```.
 - ```.setAttribute('имя_атрибута', 'значение_атрибута')``` – устанавливает указанный атрибут с указанным значением элементу. Если указанный атрибут есть у элемента, то данный метод тогда просто изменит ему значение.
 - ```.removeAttribute('имя_атрибута')``` - удаляет указанный атрибут у элемента.

#### Свойство ```attributes```
В JavaScript у каждого элемента имеется свойство ```attributes```, с помощью которого можно получить все его атрибуты в виде объекта ```NamedNodeMap```.

Данный способ может находить применение, когда вам нужно, например перебрать все атрибуты элемента.

Доступ к атрибуту в этой коллекции осуществляется по его индексу или с помощью метода ```item```. Отсчёт атрибутов в этой коллекции ведётся с 0.
```js
<p id="message" class="text" style="text-align: center;">I LOVE JAVASCRIPT</p>

<script>
// получим элемент по его идентификатору message
var message = document.querySelector('#message');
// получим его атрибуты
var attrs = message.attributes;
// переберём все атрибуты с помощью цикла (attrs.length – количество атрибутов)
for (var i = 0, length = attrs.length; i < length; i++) {
  // attrs[i] или attrs.item(i)  – обращение к атрибуту в коллекции по его порядковому номеру
  // attrs[i].name – имя атрибута
  // attrs[i].value – значение атрибута (с помощью него можно также изменить значение атрибута)
  console.log(attrs[i].name + ' = ' + attrs[i].value);
  // или с помощью метода item
  console.log(attrs.item(i).name + ' = ' + attrs.item(i).value);
  // пример как можно изменить значение через свойство value
  // if (attrs[i].name === "class") {
  //   attr[i].value = "info";
  // }
}

// в результате выполнения:
// id = message
// class = text
// style = text-align: center;

</script>
```

### Examples. 
#### Работа с атрибутом ```value```

> При измении атрибута ```value```, браузер автоматически изменяет в соответствии с ним DOM-свойство ```value```.
```html
<input name="name" type="text" value="Bob">

<script>
  var name = document.querySelector('input[name="name"]'); // получим элемент
</script>
```
Получим значение атрибута ```value``` и DOM-свойства ```value```:
```js
// получим значение атрибута value у элемента
name.getAttribute('value'); // "Bob"
// получим значение DOM-свойства value
name.value; // "Bob"

// обновим значение атрибута value, установим ему новое значение
name.setAttribute('value', 'Tom'); // "Tom"
// получим значение DOM свойства value
name.value; // "Tom"
```
> Изменение DOM-свойства value не изменяет соответствующий ему атрибут.
```js
// установим новое значение DOM-свойству value
name.value = "John";
// получим значение атрибута value у элемента
name.getAttribute('value'); // "Tom"
```
#### Получить значение ссылки ```href```
В атрибуте ```href``` - то, что мы установили в коде, а в DOM-свойстве - полный URL. Это различие продиктовано стандартом, в соответствии с которым браузер должен привести значение href к полному URL.
```js
<a id="link" href="page2.html"></a>

<script>
var page2 = document.querySelector('#link');
page2.getAttribute('href'); // page2.html
page2.href; // полный URL, например: http://localhost/page2.html
</script>
```
#### Получить значение выбранной опции ```select```
Получить значение выбранной опции ```select```
```js
<select id="mark">
  <option value="none" selected>нет оценки</option>
  <option value="1">1</option>
  <option value="2">2</option>
  <option value="3">3</option>
  <option value="4">4</option>
  <option value="5">5</option>
</select>

<script>
// получаем элемент select
var mark = document.querySelector('#mark');
// 1 способ
mark.querySelector('option:checked').value;
// 2 способ
mark.value;
</script>
```
Получить выбранные значения опций в элементе select
```js
<select id="mark" multiple>
  <option value="none" selected>нет оценки</option>
  <option value="1">1</option>
  <option value="2">2</option>
  <option value="3">3</option>
  <option value="4">4</option>
  <option value="5">5</option>
</select>

<script>
// получаем элемент select
var mark = document.querySelector('#mark');
// 1 способ (через создание массива и наполнением его значений выбранных опций)
var arr = [];
for (var i = 0, length = mark.options.length; i < length; i++) {
  if (mark.options[i].selected) {
    arr.push(mark.options[i].value);
  }
}
// 2 способ (более современный, с использованием DOM-свойства selectedOptions)
var arr = Array.from(mark.selectedOptions, option => option.value)
</script>
```