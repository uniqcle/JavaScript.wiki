В jQuery управление классами элементов осуществляется с помощью
- [Universal Methods](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Class#universal-methods) ```.attr()```/```.removeAttr()```, ```.prop()```;
- [Special Methods](https://github.com/uniqcle/JavaScript/wiki/Manipulating-jQuery-Class#special-methods) ```.addClass()```, ```.hasClass()```, ```.removeClass()```, ```.toggleClass()```.

### Universal Methods

#### ```.attr()```/```.removeAttr()```
Данные методы предназначены для работы с любыми атрибутами, а не только с ```class```.

Основное ограничение данных методов - они оперируют с ними как с целой строкой. Т.е. с их помощью, например, нельзя просто добавить какой-то один дополнительный класс к элементу или удалить его у него.  Но если работать с классами элемента не нужно по отдельности, то данные методы будут очень удобными и в этом случае лучше использовать их. 

```html
<img id="logo" class="img-responsive" src="..." alt= "">

<script>
// получим элемент #logo
var logo = $('#logo');
// получим значение атрибута class и выведем его в консоль
logo.attr('class');
// добавим/изменим значение атрибута class
logo.attr('class', 'img-fluid');
// удалим атрибут class у элемента
logo.removeAttr('class');
// или (удалить ещё можно так)
logo.attr('class', null);
</script>
```

#### ```.prop()```
Другой вариант – это работать с классами элемента не через атрибут ```class```, а через DOM-свойство ```className```. Также, как и предыдущий метод оперирует с ними, только как с целой строкой.

Обычно имена атрибутов и соответствующих им DOM-свойств совпадают. Но, например, атрибут class и соответствующее ему DOM-свойство className нет. Связано с тем, что раньше ключевые слова нельзя было использовать в качестве названия DOM-свойств. Из-за этого было выбрано в качестве названия className. 

Для работы с DOM-свойствами используется метод ```.prop()```.

```html
<img id="logo" class="img-responsive" src="..." alt= "">

<script>
// получим элемент #logo
var logo = $('#logo');
// получим значение DOM-свойства className
logo.prop('className');
// кстати в jQuery к нему можно ещё обращаться, используя class
logo.prop('class');
// изменим значение DOM-свойства className
logo.prop('className', 'img-fluid');
// удалим классы у элемента
logo.prop('class','');
// добавим классы "img-logo img-circle" к элементу
logo.prop('className', 'img-logo img-circle');
</script>
```

### Special Methods

#### ```.addClass()```
Добавляет один или несколько имен классов для выбранных элементов. Этот метод не заменяет, а добавляет класс (присоединяет к указанным элементам). Чтобы добавить к элементу несколько классов, то необходимо перечислить их через пробел.

```js
$(selector).addClass(classname,function(index,currentclass))
```

```js
$("#content").addClass("blackZone")	// добавит класс blackZone элементу с идентификатором content
$(".content").addClass("blackZone")	// добавит класс blackZone всем элементам с классом content (то есть, у этих элементов станет по меньшей мере два класса: class="content blackZone".
```

#### ```.hasClass()```
Определяет существуют ли искомые элементы с указанным именем класса, или классов.

```js
$( selector ).hasClass( classname ) // поиск с указанным классом
$( selector ).hasClass( classname  classname  ... classname ) // поиск с указанными классами
```

#### ```.removeClass()```
Удаляет один класс или несколько классов у каждого выбранного элемента.
```js
.removeClass(); // удаляет все классы у выбранных элементов.
.removeClass("class1 class2 ..."); // удаляет классы class1, class2, ... у выбранных элементов.
.removeClass(function(index, class)); // удаляет классы, список которых возвращает заданная пользователем функция. Возвращаемое ей значение должно представлять из себя строку с перечислением классов через пробел. Функция вызывается отдельно для каждого из выбранных элементов. При вызове ей передаются следующие параметры: index — позиция элемента |в наборе, class — текущий класс(ы) элемента.
```

#### ```.toggleClass()```
Добавляет класс, если у данного элемента его нет или удаляет, если этот класс у этого элемента есть.

```js
$( selector ).toggleClass( classname, state )
$( selector ).toggleClass( function(index, classname), state )
```
Метод ```toggleClass``` может вести себя как ```addClass``` или ```removeClass```. Это состояние можно установить посредством задания параметру ```state``` соответственно значения ```true``` или ```false```.

```js
("#content").toggleClass("clName1 clName2")	// "переключит" классы clName1 и clName2 у элемента с идентификатором content
$(".content").toggleClass("clName1 clName2", false) //	удалит классы clName1 и clName2 (если, конечно, такие классы имеются) у элементов с классом content
```