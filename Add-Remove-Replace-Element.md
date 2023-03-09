- [**Adding Elements**](https://github.com/uniqcle/JavaScript/wiki/Add-Remove-Replace-Element#adding-elements)
    ```createElement()```, ```createTextNode()```, ```appendChild()```/```insertBefore()```
- [**Removing Elements**](https://github.com/uniqcle/JavaScript/wiki/Add-Remove-Replace-Element#removing-elements) ```removeChild```
- [**Replacing and Cloning**](https://github.com/uniqcle/JavaScript/wiki/Add-Remove-Replace-Element#replacing-and-cloning) ```replaceChild()```, ```cloneNode```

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
#### ```insertBefore()``` 
Вставляет узел как дочерний узел элемента, для которого вызывается данный метод. 

Метод ```insertBefore(newNode,existingNode)``` имеет два параметра: 

- ```newNode``` - узел, который Вы хотите добавить, 
- ```existingNode``` - это дочерний узел элемента перед которым, необходимо вставить узел.

```js
//получаем элемент UL, содержащий список, по его id
var elementUL = document.getElementById("list");
//получить элемент li, содержащий текстовый узел "Планшет"
var elementLI = elementUL.childNodes[2];
//добавляем элемент в начало списка
//при этом он будет удалён из исходного места
elementUL.insertBefore(elementLI,elementUL.firstChild);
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
```html
<!DOCTYPE html>
<html lang="ru">
  <head>
    <meta charset="utf-8">
    <title>Клонирование элементов</title>
    <link href="style.css" rel="stylesheet">
  </head>
  <body>
    <div class="pool">

    </div>

    <template id="element-template">
      <div class="el">
        <span><!--Номер элемента--></span>
      </div>
    </template>
    <script src="script.js"></script>
  </body>
</html>
```
```js
// Контейнер для карточек
var pool = document.querySelector('.pool');

// Получаем шаблон карточки
var template = document.querySelector('#element-template').content;
var element = template.querySelector('div');

// Клонируем и наполняем элементы в цикле

for (var i = 1; i <= 10; i++) {
  var clonedElement = element.cloneNode(true);
  clonedElement.children[0].textContent = i;
  pool.appendChild(clonedElement);
}
```

<details>
<summary> TO-DO List </summary>

```js
var list = document.querySelector('.todo-list');
var items = list.children;
var emptyListMessage = document.querySelector('.empty-tasks');
var newItemForm = document.querySelector('.add-form');
var newItemTitle = newItemForm.querySelector('.add-form-input');
var taskTemplate = document.querySelector('#task-template').content;
var newItemTemplate = taskTemplate.querySelector('.todo-list-item');

var toggleEmptyListMessage = function () {
  if (items.length === 0) {
    emptyListMessage.classList.remove('hidden');
  } else{
    emptyListMessage.classList.add('hidden');
    }
};

var addCheckHandler = function (item) {
  var checkbox = item.querySelector('.todo-list-input');
  checkbox.addEventListener('change', function () {
    item.remove();
    toggleEmptyListMessage();
  });
};

for (var i = 0; i < items.length; i++) {
  addCheckHandler(items[i]);
}

newItemForm.addEventListener('submit', function (evt) {
  evt.preventDefault();

  var taskText = newItemTitle.value;
  var task = newItemTemplate.cloneNode(true);
  var taskDescription = task.querySelector('span');
  taskDescription.textContent = taskText;
  addCheckHandler(task);
  
   
  list.appendChild(task);
  toggleEmptyListMessage();
  newItemTitle.value = '';
});
```

</details>

<details>
<summary>Chat</summary>

```js
var chatContent = document.querySelector('.chat-content'); 
var messageTemplate = document.querySelector('#message-template').content; 
var chatMessage = messageTemplate.querySelector('.chat-message'); 

var chatForm = document.querySelector('.chat-form');
var chatFormInput = chatForm.querySelector('.chat-form-input'); 
var chatFormButton = chatForm.querySelector('.chat-form-button'); 

console.log(chatFormButton);  
 
var addCloseHandler = function(chatMessage){
  var closeBtn = chatMessage.querySelector('.chat-message-button'); 
  closeBtn.addEventListener('click', function(){
    chatMessage.remove();   
  }); 
} 
 

chatForm.addEventListener('submit', function(evt){
  evt.preventDefault(); 
 
  var newChatMessage = chatMessage.cloneNode(true)
  
  addCloseHandler(newChatMessage);
  
  var chatMessageText = newChatMessage.querySelector('.chat-message-text'); 
  chatMessageText.textContent = chatFormInput.value; 
  chatContent.appendChild(newChatMessage); 
  chatFormInput.value = '';

}); 
```

</details>