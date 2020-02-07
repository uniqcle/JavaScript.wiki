- [Form Object](https://github.com/uniqcle/JavaScript/wiki/Forms#form-object) 
- Checkboxes
- Radio Buttons
- Input Fields
- Dropdowns (Select Elements)
- Text Areas

### Form Object
```html
<FORM
 NAME="Имя_формы"
 TARGET="Имя_окна"
 ACTION="Адрес_URL_CGI-приложения"
 METHOD="GET" или "POST"
 ENCTYPE="Кодировка_данных"
 onSubmit="Обработчик_события_Submit">
 . . .
 определение полей и органов управления
 . . .
</FORM>
```
Для идентификации формы и ее элементов через javaScript можно воспользоваться двумя атрибутами: ```name``` и ```id```.

```js
document.forms[0].                      // первый элемент массива форм
document.getElementById("f").           // объект форма c id=f
document.getElementsByTagName("f1").   // массив объектов с именем f1
```
#### Когда использовать name, а когда id?

- В случае, когда мы используем javaScript для динамичности и интерактивности веб-страниц, но, при этом отправлять данные с формы на сервер не требуется, то для идентификации используется атрибут ```id```.

- Атрибут ```name``` необходим для того, чтобы отправить форму на сервер.