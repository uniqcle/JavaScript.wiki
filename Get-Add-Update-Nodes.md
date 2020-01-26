- **Доступ к тексту**
  - [nodeValue](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#nodevalue)
  - [textContent](https://github.com/uniqcle/JavaScript/wiki/Get-Add-Update-Nodes#textcontent)
  - innerText
  - outerText
  - innerHTML
  - outerHTML
 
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
Устанавливает/получает только текст

#### ```outerText```

#### ```innerHTML``` 
Устанавливает/получает текст и разметку

#### ```outerHTML```

 
