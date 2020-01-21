- **Ручной обход дерева, начиная с корневого элемента**
- **Поиск по ID, тегу или названию класса**
- **Поиск по CSS-селектору (querySelector/querySelectorAll)**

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