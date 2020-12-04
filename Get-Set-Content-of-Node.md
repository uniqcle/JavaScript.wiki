  - [nodeValue](https://github.com/uniqcle/JavaScript/wiki/Get-Set-Content-of-Node#nodevalue)
  - [textContent](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#textcontent)
  - [innerText](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#innertext)
  - [outerText](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#outertext)
  - [innerHTML](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#innerhtml)
  - [outerHTML](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#outerhtml)
  - [Get Value Of Element's Form](https://github.com/uniqcle/JavaScript/wiki/Get-Set-Content-of-Node#get-value-of-elements-form)


 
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

#### Get Value Of Element's Form

```html
<select id="ddlViewBy">
  <option value="1">test1</option>
  <option value="2" selected="selected">test2</option>
  <option value="3">test3</option>
</select>
```
```js
var e = document.getElementById("ddlViewBy");
var strUser = e.options[e.selectedIndex].value;
/////////////////
var e = document.getElementById("ddlViewBy");
var strUser = e.options[e.selectedIndex].text;
```