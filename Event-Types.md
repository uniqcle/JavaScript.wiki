* [Resource events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#resource-events)
* [Mouse Events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#mouse-events)
* [Keyboard Events](https://github.com/uniqcle/JavaScript/wiki/Event-Types#keyboard-events)
* Frame/Object Events
* Form Events
* Drag Events
* Animation Events
* Clipboard Events
* Media Events
* Transition Events
* Server-Sent Events
* Touch Events
* Print Events
* Misc Events

### ```Resource events```
События пользовательского интерфейса происходят когда пользователь взаимодействует с интерфейсом самого браузера, а не с веб-страницей. 

| Событие  |     Описание    |   
|----------|:--------------|  
| ```load``` | Загрузка веб-страницы завершена |
| ```unload``` | Веб-страница выгружена (в результате запроса другой страницы) |
| ```error``` | Браузер встретил ошибку JS |
| ```resize``` | Размер окна браузера был изменен |
| ```scroll``` | Пользователь прокрутил страницу вниз или вверх |

### ```Mouse Events```
| Событие  |     Описание    |   
|----------|:--------------|  
| ```mousedown``` | кнопка мыши нажата над некоторым элементом, но ещё не отпущена. |
| ```mouseup``` | кнопка мыши отпущена |
| ```click ``` | Клик мыши. ```mousedown -> mouseup -> click``` |
| ```contextmenu``` | Клик правой кнопкой мыши.  ```mousedown -> mouseup -> contextmenu``` |
| ```dblclick``` | Двойной клик. ```mousedown -> mouseup -> click -> mousedown -> mouseup -> click -> dblclick``` |
| ```mouseover``` | Курсор мыши входит в область, принадлежащей элементу или одному из его детей. |
| ```mouseout``` | Когда курсор мыши уходит из области, принадлежащей элементу или одному из его детей. |
| ```mousemove``` | Когда курсор мыши перемещается внутри области |
| ```mouseenter``` | Указатель мыши входит в область, принадлежащую элементу. Это событие часто используется вместе с событием ```mouseleave```, которое происходит, когда указатель мыши уходит из области, принадлежащей элементу. Событие ```mouseenter``` подобно событию ```mouseover``` и отличается от него только тем, что событие ```mouseenter``` не всплывает |
| ```mouseleave``` | Указатель мыши уходит из области, принадлежащей элементу. Событие ```mouseleave``` подобно событию ```mouseout``` и отличается от него только тем, что событие ```mouseleave``` не всплывает |

### Keyboard Events
Порядок возникновения событий: ```keydown -> keypress -> keyup```

| Событие  |     Описание    |   
|----------|:--------------|  
| ```keydown``` | Пользователь нажал клавишу. Если он удерживает клавишу, событие повторяется. |
| ```keyup``` | Пользователь отпустил клавишу |
| ```keypress``` | Вставляется символ. Если удерживается - событие повторяется. |