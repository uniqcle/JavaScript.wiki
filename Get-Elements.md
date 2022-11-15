- **Ручной обход дерева, начиная с корневого элемента**
- **Поиск по ID, тегу или названию класса**
  - [```getElementById()```](https://github.com/uniqcle/JavaScript/wiki/Get-Elements#getelementbyid)
  - [```getElementsByClassName()```](https://github.com/uniqcle/JavaScript/wiki/Get-Elements#getelementsbyclassname)
  - [```getElementsByTagName()```](https://github.com/uniqcle/JavaScript/wiki/Get-Elements#getelementsbytagname)
  - [```getElementsByName()```](https://github.com/uniqcle/JavaScript/wiki/Get-Elements#getelementsbyname)
- **Поиск по CSS-селектору (querySelector/querySelectorAll)**
  - [```querySelector()```](https://github.com/uniqcle/JavaScript/wiki/Get-Elements#queryselector)
  - [```querySelectorAll()```](https://github.com/uniqcle/JavaScript/wiki/Get-Elements#queryselectorall)
- **Выбор эл-в из коллекции NodeList**
  - [Метод ```item()```](https://github.com/uniqcle/JavaScript/wiki/Get-Elements#item)
  - [Синтаксис массивов](https://github.com/uniqcle/JavaScript/wiki/Get-Elements#elements)


### Ручной обход дерева

**Свойства, позволяющие войти в дерево**

Но перед тем как начать перемещаться по узлам дерева нам в него необходимо как-то попасть. Войти в DOM можно с помощью ```document.childNodes[0]```, ```document.firstChild```, ```document.lastChild```, ```document.documentElement``` и ```document.body```.

Свойство ```document.documentElement``` - возвращает элемент документа, который является корневым. В HTML документах корневым элементом является элемент html. Данное свойство доступно только для чтения.
Свойство document.body - возвращает узел body текущего документа или null, если такой элемент не существует.

```js
nodeHtml = document.documentElement //html
nodeBody = nodeHtml.lastChild //body
nodeP = nodeBody.childNodes[0] //p
nodeP.nodeValue //null
nodeP.nodeType //1
nodeP.nodeName //p
nodeText1 = nodeP.firstChild //#text "I "
nodeStrong = nodeText1.nextSibling //strong
nodeText2 = nodeStrong.firstChild //#text "LOVE"
nodeStrong = nodeText2.parentNode //strong
nodeText3 = nodeStrong.nextSibling //#text " JAVASCRIPT"
nodeText3.nodeValue //" JAVASCRIPT"
nodeText3.nodeType //3
nodeText3.nodeName //#text
nodeText3.nodeValue = " HTML, CSS AND JAVASCRIPT!"; //#text " HTML, CSS AND JAVASCRIPT!"
```


### Поиск по ID, тегу или названию класса

### ```getElementById()```

Возвращает элемент в документе, имеющий указанный идентификатор (id="elementID"), в виде объекта Node (узла).

### ```getElementsByClassName()```

Возвращает объект NodeList, представляющий собой коллекцию элементов (узлов), имеющих указанное в параметре этого метода имя класса.
```js
var elementsList = document.getElementsByClassName("list");
for (var i=0; i<elementsList.length; i++) {
 //elementsList[i] - i узел в коллекции NodeList
}
```
> Если вы хотите получить элементы, имеющие несколько указанных классов, то их необходимо в параметре данного метода разделить с помощью пробела. Например, получить коллекцию узлов, имеющих классы classl и class2. ```document.getElementsByClassName("classl class2");```

### ```getElementsByTagName()```

Возвращает все найденные элементы в документе, имеющих указанный тег.

```js
//Получить коллекцию элементов LI
      var elementsList = document.getElementsByTagName("LI");
      //перебрать все элементы в коллекции
      for (var i=0; i<elementsList.length; i++) {
        //изменить цвет фона элемента
        elementsList[i].style.backgroundColor = "pink";
```
еще
```js
//Получить коллекцию элементов UL
var elementsUL = document.getElementsByTagName("UL");
//Получить 1 узел в этой коллекции
var elementUL = elementsUL[0]; 
//Получить коллекцию Дочерних элементов LI узла elementUL
var elementsLI = elementUL.getElementsByTagName("LI");
//перебрать все элементы в коллекции
for (var i=0; i<elementsLI.length; i++) {
  //изменить цвет фона элемента
  elementsLI[i].style.fontSize = "30px";
}
```

### ```getElementsByName()```

Возвращает все найденные элементы в документе, имеющих указанное имя (значение атрибута name), в виде объекта NodeList (коллекции узлов).
```js
<html>
  <head></head>
  <body>
    Phone:
    <input type="text" name="phone">
    Another phone:
    <input type="text" name="phone">
    <p>...</p>
    <p>...</p>
    <script>
      //Получить коллекцию элементов, имеющих атрибут name со значением phone
      var elementsList = document.getElementsByName("phone");
      //перебрать все элементы в коллекции
      for (var i=0; i<elementsList.length; i++) {
        //изменить цвет фона элемента
        elementsList[i].style.backgroundColor = "pink";
      }
    </script>
  </body>
</html>
```
### Поиск по CSS-селектору

### ```querySelector()```

Возвращает первый найденный элемент в документе (для document) или среди дочерних узлов (для node), который соответствует CSS селектору, указанному в качестве параметра данного метода. 
```js
 //Получить первый найденный элемент, соответствующий селектору #main p
      var elementP = document.querySelector("#main p");
      //изменить цвет текста элемента
      elementP.style.color = "blue";
```
еще
```js
//Получить коллекцию элементов DIV
var elementsDIV = document.getElementsByTagName("DIV");
//Получить 1 узел в этой коллекции
var elementDIV = elementsDIV[0]; 
//Получить узел p, расположенный сразу же после узла h1 
//Поиск узла производить среди дочерних узлов узла, который хранится в переменной elementDIV
var elementP = elementDIV.querySelector("h1+p");
//изменить размер шрифта элемента
elementP.style.fontSize = "30px";
```
### ```querySelectorAll()```

Возвращает все найденные элементы в документе (для document) или среди дочерних узлов (для node), которые соответствуют CSS селектору, указанному в качестве параметра данного метода, в виде объекта NodeList (коллекции узлов). Обращение к узлам в коллекции осуществляется по индексу. 
```js
var elementsList = document.querySelectorAll("#main p");
for (var i=0; i<elementsList.length; i++) {
 //elementsList[i] - i узел в коллекции NodeList
}
let img = document.querySelectorAll("img[src='meh.png']"); 

querySelector("div + img"); // img, внутри родителя div
```
### Выбор эл-в из коллекции NodeList

#### **```item()```**

Возвращает конкретный узел из NodeList. Необходимо указать номер искомого элемента в качестве параметра. 
```js
var elements = document.getElementsByClassName('hot');
if(elements.length > 1){
  firstElement = elements.item(0);
}
```
#### **```elements[]```**

В квадратных скобках указывается индекс искомого элемента. 
```js
var elements = document.getElementsByClassName('hot');

if(elements.length > 1){
	firstElement = elements[0];
	console.log(firstElement); 
}
```