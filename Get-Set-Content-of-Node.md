- **Access to text and html**
  - [nodeValue](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#nodevalue)
  - [textContent](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#textcontent)
  - [innerText](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#innertext)
  - [outerText](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#outertext)
  - [innerHTML](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#innerhtml)
  - [outerHTML](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#outerhtml)
- [**Adding Elements**](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#adding-elements)
    ```createElement()```, ```createTextNode()```, ```appendChild()```/```insertBefore()```
- [**Removing Elements**](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#removing-elements)
- [**Replacing and Cloning**](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#replacing-and-cloning) ```replaceChild()```, ```cloneNode```

 
#### ```nodeValue```   
Доступ к текстовому узлу. Св-во nodeValue применимо к текстовому узлу, а не к элементу, содержащему этот текст. 
```html
<li id="one" class="hot">Я люблю <em>свежий</em> инжир</li>
```
```js
var elementLi = document.getElementById('one'); 
var em = elementLi.firstChild.nodeValue; 
console.log(em);  //Я люблю 
```
```js
var elementLi = document.getElementById('one'); 
var em = elementLi.firstChild.nextSibling.nextSibling.nodeValue; 
console.log(em);  //Инжир
```


#### ```textContent``` 
Свойство ```textContent``` устанавливает/получает только текст указанного узла и всех его потомков.
```js
//Получить текстовый контент узла (node):
node.textContent
//Установить узлу текстовый контент "Text":
node.textContent = "Text"
```
```html
<li id="one" class="hot">Я люблю <em>свежий</em> инжир</li>
```
```js
var one = document.getElementById('one'); 
console.log(one.textContent); //Я люблю свежий инжир
```

#### ```innerText```   
Устанавливает/получает только текст. ```innerText``` "как бы копирует" текст в веб-браузере, который отображается HTML кодом, расположенным между открывающим и закрывающим тегом. 

```Node.textContent``` - это альтернативное свойство, которое имеет ряд отличий:

 - ```textContent``` получает содержимое всех элементов, включая  ```<script>``` и ```<style>```, тогда как ```innerText``` этого не делает.

 - ```innerText``` умеет считывать стили и не возвращает содержимое скрытых элементов, тогда как ```textContent``` этого не делает.

#### ```outerText```
Подставляет только текст, убирая теги в элементе, в котором он заключен. 
```js
var one = document.getElementById('one'); 
one.outerText = 'Какой то текст'; 
```

#### ```innerHTML``` 
Устанавливает или возвращает HTML контент, расположенный между открывающим и закрывающим тегом элемента.
```js
var one = document.getElementById('one'); 

one.innerHTML = "<i>Текст курсивом</i>"; 
```

#### ```outerHTML```
Устанавливает или возвращает HTML контент, представляющий сам элемент и его дочерние элементы.
```js
var one = document.getElementById('one'); 

one.outerHTML = "<li id = 'test'>Обучный текст <strong>Жирный</strong></li>"; 
```
### Adding Elements

#### 1 шаг. ```createElement()```

Для начала мы создаем новый элемент при помощи метода ```createElement()```. Этот узел элемента сохраняется в переменной. 

Созданный таким образом узел не входит в состав DOM он попадает на этапе 3. 

#### 2 шаг. ```createTextNode()```

Создает новый текстовый узел. Он, опять же, сохраняется в переменной. 

#### 3 шаг. ```appendChild()```

Прикрепляется к дереву DOM. Позволяет указать к какому элементу вы хотите добавить в качестве дочернего. 
```js
// Создаем новый элемент и сохраняем его в переменной.
var newEl = document.createElement('li');

// Создаем текстовый узел и сохраняем его в переменной.
var newText = document.createTextNode('зернистый творог');

// Прикрепляем новый текстовый узел к новому элементу.
newEl.appendChild(newText);

// Находим позицию, на которую должен быть поставлен новый элемент.
var position = document.getElementsByTagName('ul')[0];

// Ставим новый элемент на эту позицию.
position.appendChild(newEl);
```

### Removing Elements
#### 1 шаг. 
Находим элемент, кот. необходимо удалить и сохраняем в переменную. 

#### 2 шаг. 
Находим родительский элемент с помощью ```parentNode``` и также сохраняем в переменную.

#### 3 шаг. 
Удаляем элемент из родительского элемента методом ```removeChild()```

```js
// Подготавливаем элемент к удалению из переменной.
var removeEl = document.getElementsByTagName('li')[3];

// Определяем элемент, содержащий удаляемый объект.
var containerEl = document.getElementsByTagName('ul')[0]; // аналог var containerEl  = removeEl.parentNode; 

// Удаляем элемент.
containerEl.removeChild(removeEl);
```
### Replacing and Cloning
#### ```replaceChild```

Заменяет один дочерний узел другим. 
```js
parentnode.replaceChild(newnode,oldnode).
```
Пример
```js
//Создать новый элемент li
var elementLI = document.createElement("LI");
//Создать новый текстовый узел, содержащий текст "Смартфон"
var textSmartPhone = document.createTextNode("Cмapтфoн");
//добавить к только что созданному элементу li текстовый узел, содержащий текст "Смартфон"
elementLI.appendChild(textSmartPhone);
//получить элемент ul с id="myTech"
var myTech = document.getElementById("myTech");
//заменим первый дочерний узел (элемент li с индексом О) элемента ul на только что созданный узел
myTech.replaceChild(elementLI,myTech.childNodes[0]);
```
#### ```cloneNode```
Создаёт копию узла, который он возвращает в качестве результата. Обычно следующим действием после клонирования узла является его вставка в документ с помощью метода ```appendChild()``` или ```insertBefore()```.

Данный метод имеет один необязательный параметр ```(deep)```, который может принимать одно из следующих значений:

- ```true``` - клонирует узел, его атрибуты и всех его потомков.
- ```false``` (по умолчанию) - клонирует только узел и его атрибуты.

Пример, клонировать первый узел списка и вставить его в конец.
```js
//получить элемент, имеющий id="myTech"
var myTech = document.getElementById("myTech");
//получить узел, который мы хотим клонировать
var myPhone = myTech.firstChild;
//клонировать узел
var myClone = myPhone.cloneNode(true);
//вставить узел в конец списка
myTech.appendChild(myClone);
```