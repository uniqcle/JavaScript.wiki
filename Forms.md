- [Form Object](https://github.com/uniqcle/JavaScript/wiki/Forms#form-object) 
- [Buttons](https://github.com/uniqcle/JavaScript/wiki/Forms#buttons-button-submit-reset) ```button```, ```submit```, ```reset```
- [Input Fields](https://github.com/uniqcle/JavaScript/wiki/Forms#input-fields-text-textarea) ```text```, ```textarea```
- [Checkboxes & Radio Buttons](https://github.com/uniqcle/JavaScript/wiki/Forms#checkboxes--radio-buttons-checkbox-radio) ```checkbox```, ```radio```
- [Select](https://github.com/uniqcle/JavaScript/wiki/Forms#select-select) ```select```
- [Files](https://github.com/uniqcle/JavaScript/wiki/Forms#files) ```file```

### Form Object
```html
<FORM
 name="Имя_формы"
 target="Имя_окна"
 action="(англ. «действие») Файл на сервере с кодом для отработки отосланных данных"
 method="GET" или "POST"
 enctype="Кодировка_данных"
 onSubmit="Обработчик_события_Submit">
 . . .
 определение полей и органов управления
 . . .
</FORM>
```
Для идентификации формы и ее элементов через javaScript можно воспользоваться двумя атрибутами: ```name``` и ```id```.

```js
var form = document.forms[0].                      // первый элемент массива форм
var form = document.getElementById("f").           // объект форма c id=f
var form = document.forms["f"];                    // объект с именем f  
```
#### Когда использовать name, а когда id?

- В случае, когда мы используем javaScript для динамичности и интерактивности веб-страниц, но, при этом отправлять данные с формы на сервер не требуется, то для идентификации используется атрибут ```id```.

- Атрибут ```name``` необходим для того, чтобы отправить форму на сервер.

#### Свойства самой формы. Тега форм. 

| Свойство  |     Значение    |   
|----------|:--------------|  
| ```action``` | Содержит значение параметра ```ACTION``` |
| ```elements``` | Массив всех элементов (полей и органов управления), определенных в форме ```encoding``` Содержит значение параметра ```ENCTYPE``` ```text/plain``` (обычный текст), ```application/x-www-dorm-urlencoded``` (для метода Post отправки формы), ```multipart/form-data``` (для метода Post, если прикрепляются файлы) |
| ```length``` | Размер массива ```elements``` |
| ```method``` | Содержит значение параметра ```METHOD``` |
| ```target``` | Содержит значение параметра ```TARGET``` |

Второй набор свойств определяется набором полей и органов управления, входящих в состав формы. Для каждого такого элемента можно указать свое имя. Это позволяет обращаться к элементу не только через массив elements, но и как к отдельному
свойству формы. 

<details> 
<summary>  Форма с полями </summary> 

```html
<form name="f_name" method="get" action="javascript: f()">

 <input name="i_name" size="30" type="text" value="текст">

 <textarea name="mess"></textarea>

 <input type="checkbox" name="chName" id="chId" value="yes" />да

 <input type="radio" name="rName" id="rId" value="yes" />да

 <input type="file" name="fName" id="fId" />

 <input type="password" name="pName" id="pId" />

 <input type="hidden" name="hName" id="hId"  value=“hid"/> 

 <select name="sName" id="sId" multiple="multiple" >
   <option name="opt1Name" id="opt1Id" value="1">text1
   <option name="opt2Name" id="opt2Id" value="2">text2
 </select>
</form>
```

</details>

При щелчке на кнопке ```submit``` данные на сервер будут пересылаться в форме переменная=значения в следующем формате:
```phpt
i_name = текст
mess = ""
chName= yes
rName = yes
fName = путь файла
pName = ""
hName= hid
sName=1 или 2
```

#### Методы формы
```Submit()```  использование кнопки ```submit```
```Reset()```  использование кнопки ```reset```

> Метод submit() формы применяется для отправки формы из JavaScript-программы

#### Обращение к элементам

```js
<form>
  <input type="radio" name="age" value="10">
  <input type="radio" name="age" value="20">
</form>

<script>
var formObject = document.forms[0];
var elems = formObject.elements.age;
alert(elems[0].value); // 10, первый input

var elemAge = formObject.elements["age"];
elemAge[1].value; //20
</script>

szTxt=document.frm.btn.value;
```

### Buttons ```button```, ```submit```, ```reset```

Кнопки ```submit``` и ```reset``` предназначены в основном для создания форм, работающих «в паре» с серверными приложениями. 
```html
<INPUT type="button"  name="Имя_кнопки"  value="Надпись_на_кнопке"  onClick="Обработчик_события">
```

| Свойство  |     Значение    |   
|----------|:--------------|  
| ```name``` | Имя объекта |
| ```value``` | Надпись на кнопке |


| Метод |     Значение    |   
|----------|:--------------|  
| ```click()``` | Вызов этого метода тождественен щелчку мышкой по кнопке | 



### Input Fields ```text```, ```textarea```
```text```
```html
<input type="text"
 name="Имя_текстового_поля"
 value="Значение_по_умолчанию"
 size="Размер_поля"
 maxlength="Максимальное_число_символов"
 onBlur="Обработчик_события"
 onChange="Обработчик_события"
 onFocus="Обработчик_события"
 onSelect="Обработчик_события">
```

| Свойство  |     Значение    |   
|----------|:--------------|  
| ```name``` | Имя объекта |
| ```value``` | Текущее содержимое поля редактирования (введенный текст) |
| ```defaultValue``` | Начальное содержимое поля |

Сразу после отображения поля редактирования свойства ```defaultValue``` и ```value``` хранят одинаковые строки. Когда пользователь редактирует текст, все изменения отражаются в свойстве ```value```. 

| Метод |     Значение    |   
|----------|:--------------|  
| ```focus``` | происходит при получении фокуса |
| ```blur``` | происходит при потере фокуса |
| ```change``` | происходит при изменении значения поля |
| ```select``` | происходит при выделении текста в текстовом поле |
| ```keydown``` | происходит при нажатии клавиши клавиатуры |
| ```keypress``` | происходит при нажатии клавиши клавиатуры для печатаемых символов |
| ```keyup``` | происходит при отпускании ранее нажатой клавиши клавиатуры | 

```textarea```
```html
<TEXTAREA
 name="Имя_поля_textarea"
 rows="Количество_строк"
 cols="Количество_столбцов"
 wrap="Режим_свертки_текста"
 onBlur="Обработчик_события"
 onChange="Обработчик_события"
 onFocus="Обработчик_события"
 onSelect="Обработчик_события">
 Отображаемый текст
</TEXTAREA>
```

Значение по умолчанию (отображаемый текст) здесь задается в явном виде между тегами ```<TEXTAREA> ... </TEXTAREA>```. Несмотря на это, из сценариев JavaScript доступ к введенному тексту производится так же, как и в случае работы с однострочным тестовым полем – через свойства ```value``` и ```defaultValue```. 

Для объекта textarea определен и такой же набор свойств и методов, что и для объекта ```text```. 

> **Используйте textarea.value вместо textarea.innerHTML**

> **Обратим внимание:** хоть элемент <textarea>...</textarea> и хранит своё значение как вложенный HTML, нам не следует использовать textarea.innerHTML для доступа к нему.

> Там хранится только тот HTML, который был изначально на странице, а не текущее значение.

### Checkboxes & Radio Buttons ```checkbox```, ```radio```

```checkbox```
```js
<input type="checkbox"
 name="Имя_переключателя_checkbox"
 value="Значение"
 checked
 onClick="Обработчик_события">
```
Параметр ```value``` никак не влияет и на внешний вид переключателя на странице HTML. Если надо задать текст, поясняющий назначение переключателя, то он задается обычными средствами HTML.

| Свойства |     Значение    |   
|----------|:--------------|  
| ```name``` | Имя объекта |
| ```value``` | Значение checkbox |
| ```checked``` | Состояние флажка: ```true``` - флажок установлен, ```false``` - флажок не установлен. |
| ```defaultChecked``` | Отражает наличие атрибута CHECKED: ```true``` - есть, ```false``` - нет. |

| Метод |     Значение    |   
|----------|:--------------|  
| ```click()``` | Вызов этого метода меняет состояние флажка. Устанавливается во включенное состояние. |

```js
<form name="myForm">
    <input type="checkbox" name="enabled" checked><span>Включить</span>
</form>
<div id="printBlock"></div>
<script>
var enabledBox = document.myForm.enabled;
 
function onclick(e){
    var printBlock = document.getElementById("printBlock");
    var enabled = e.target.checked;
    printBlock.textContent = enabled;
}
 
enabledBox.addEventListener("click", onclick);
</script>
```

```radio```
```js
<input type="radio"
 name="Имя_переключателя_radio"
 value="Значение"
 checked
 onClick="Обработчик_события">
```

Назначение параметров ```name```, ```value``` и ```checked``` переключателя ```radio``` такое же, как и у переключателя ```checkbox```. Отличие заключается в том, что все переключатели ```radio```, принадлежащие к одной группе, должны иметь
одинаковые имена, определенные параметром ```name``` (все переключатели ```checkbox``` должны называться по-разному).

Но, для того чтобы сервер или сценарий JavaScript, обрабатывающий форму, могли узнать, какой же из переключателей ```radio``` группы находится во включенном состоянии, все такие переключатели должны иметь различные значения
```value``` (значения параметров ```value``` переключателей ```checkbox``` могут быть одинаковыми). Кроме того, только один из переключателей ```radio``` может быть определен с параметром ```checked```. 

```html
<form name="myForm">
    <input type="radio" name="languages" checked="checked" value="Java" /><span>Java</span>
    <input type="radio" name="languages" value="C#" /><span>C#</span>
    <input type="radio" name="languages" value="C++" /><span>C++</span>
</form>
```

> Свойства и методы ```checkbox``` и ```radio``` идентичны! Добавляется ```length``` Количество переключателей типа ```radio```, определенных в группе с именем, заданным параметром ```name```

<details> 
<summary>  Элементы radio </summary> 

```js
    var elForm = document.forms['myform']; 
    elCheckboxes = elForm.elements.language; 

    var handler = function(){
    	console.log('Изменение radio'); 
    }

    for(var i = 0; i < elCheckboxes.length; i++){
    	elCheckboxes[i].onclick = handler; 
    }
```
</details>


### Select ```select```
```html
<select
 name="Имя_списка_select"
 size="Количество_строк"
 multiple
 onBlur="Обработчик_события"
 onChange="Обработчик_события"
 onFocus="Обработчик_события">
 <option value="Значение" selected>Строка 1</option>
 <option value="Значение">Строка 2</option>
 ...
</select>
```
Параметр ```size``` задает количество строк, видимых на экране. 

Если ```size``` имеет значение 1 (значение по умолчанию), то список выбора снабжается выпадающим меню. 

Если ```size``` больше одного, то строки для выбора размещаются в окне с прокруткой. Заметим, что ширина списка определяется по содержимому и рассчитывается так, чтобы в списке смогла разместиться самая длинная строка.

Если указан параметр ```multiple```, то список выбора позволяет производить множественный выбор.  

#### Свойства объекта ```select```

| Свойства |     Значение    |   
|----------|:--------------|  
| ```name``` | Имя объекта |
| ```length``` | Количество элементов (строк) в списке |
| ```selectedIndex``` | Номер выбранного элемента или первого элемента среди нескольких выбранных (если указан параметр
```multiple``` и пользователь выбрал в списке несколько элементов) |
| ```options``` | Массив объектов, соответствующих элементам списка, заданным при помощи оператора ```<option>``` |

#### Методы объекта select
Для объекта select определено два метода, не имеющих параметров, ```focus()```, ```change``` и ```blur()```.

Оператор ```<option>``` может иметь два параметра – ```value``` и ```selected```. 

Параметр ```value``` на внешний вид списка не влияет и определяет значение, которое передается серверу или обрабатывается JS. Текст, отображаемый в строках списка, размещается сразу после оператора <option>.

С помощью параметра ```selected``` отмечаются строки списка, выделенные по умолчанию при начальном отображении формы. 

#### Свойства объекта ```option```

| Свойства |     Значение    |   
|----------|:--------------|  
| ```name``` | Значение параметра ```name``` |
| ```value``` | Значение параметра ```value``` |
| ```text``` | Текст, указанный после оператора <option> |
| ```index``` | Порядковый номер (индекс) элемента списка |
| ```selected``` | Если элемент выбран - ```true```, в противном случае – ```false```. Свойство доступно и для записи, то есть с его помощью сценарий может выбрать элемент |
| ```defaultSelected``` | Если параметр ```selected``` присутствует в определении элемента списка, свойство имеет значение ```true```, в противном случае – ```false```  |

<details> 
<summary>  Получим первый элемент списка</summary> 

```html
<form name="myForm">
    <select name="language" size="4">
        <option value="JS" selected="selected">JavaScript</option>
        <option value="Java">Java</option>
        <option value="CS">C#</option>
        <option value="CPP">C++</option>
    </select>
</form>
<script>
var firstLanguage = myForm.language.options[0];
document.write("Index: " + firstLanguage.index + "<br/>");
document.write("Text: " + firstLanguage.text + "<br/>");
document.write("Value: " + firstLanguage.value + "<br/>");
</script>
```

</details> 

<details> 
<summary>  Добавление и удаление объектов списка</summary> 

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
</head>
<body>
<form name="myForm">
    <select name="language" size="5">
        <option value="JS" selected="selected">JavaScript</option>
        <option value="Java">Java</option>
        <option value="CS">C#</option>
        <option value="CPP">C++</option>
    </select>
    <p><input type="text" name="textInput" placeholder="Введите текст" /></p>
    <p><input type="text" name="valueInput" placeholder="Введите значение" /></p>
    <p><input type="button" name="addButton" value="Добавить" /><input type="button" name="removeButton" value="Удалить" /></p>
</form>
 
<script>
var addButton = myForm.addButton, 
    removeButton = myForm.removeButton, 
    languagesSelect = myForm.language;
// обработчик добавления элемента
function addOption(){
    // получаем текст для элемента
    var text = myForm.textInput.value;
    // получаем значение для элемента
    var value = myForm.valueInput.value;
    // создаем новый элемента
    var newOption = new Option(text, value);
    languagesSelect.options[languagesSelect.options.length]=newOption;
}
// обработчик удаления элемент
function removeOption(){
     
    var selectedIndex = languagesSelect.options.selectedIndex;
    // удаляем элемент 
    languagesSelect.options[selectedIndex] = null;
}
 
addButton.addEventListener("click", addOption);
removeButton.addEventListener("click", removeOption);
</script>
</body>
</html>
```

</details>

<details> 
<summary>  События select </summary> 

```html
<form name="myForm">
    <select name="language" size="5">
        <option value="JS" selected="selected">JavaScript</option>
        <option value="Java">Java</option>
        <option value="CS">C#</option>
        <option value="CPP">C++</option>
    </select>
</form>
<div id="selection"></div>
<script>
var languagesSelect = myForm.language;
 
function changeOption(){
     
    var selection = document.getElementById("selection");
    var selectedOption = languagesSelect.options[languagesSelect.selectedIndex];
    selection.textContent = "Вы выбрали: " + selectedOption.text;
}
 
languagesSelect.addEventListener("change", changeOption);
</script>
```

</details>


<details> 
<summary>  Использование событий form </summary> 

```js
var elForm, elSelectPackage, elPackageHint, elTerms, elTermsHint; // Объявляем переменные
elForm          = document.getElementById('formSignup');          // Сохраняем элементы
elSelectPackage = document.getElementById('package');
elPackageHint   = document.getElementById('packageHint');
elTerms         = document.getElementById('terms');
elTermsHint     = document.getElementById('termsHint');

function packageHint() {                                 // Объявляем функцию
  var pack = this.options[this.selectedIndex].value;     // Получаем выбранный вариант
  if (pack === 'monthly') {                              // Если выбрана подписка на месяц
    elPackageHint.innerHTML = 'Сэкономьте 100 ₽, оплатив подписку на год!';//Отображаем это сообщение
  } else {                                               // Иначе
    elPackageHint.innerHTML = 'Прекрасный выбор!';            // Отображаем это сообщение
  }
}

function checkTerms(event) {                             // Объявляем функцию
  if (!elTerms.checked) {                                // Если флажок сброшен
    elTermsHint.innerHTML = 'Вы должны согласиться с условиями соглашения.'; // Отображаем сообщение
    event.preventDefault();                              // Не отправлять форму
  }
}

//Создаем слушатели событий: событие submit вызывает checkTerms(), событие change вызывает packageHint()
elForm.addEventListener('submit', checkTerms, false);
elSelectPackage.addEventListener('change', packageHint, false);
```

</details>

### Files 
```html
<input type="file" id = "file" multiple="multiple" name="files[]" accept="image" required="required" title="Необходимо выбрать минимум один файл" />```
```
```js
  var fileName = document.getElementById('file'); 
  console.log(fileName.files.length);
  console.log(fileName.files[0]); // Первый файл
```

```https://learn.javascript.ru/formdata```

```https://developer.mozilla.org/ru/docs/Web/API/FormData```