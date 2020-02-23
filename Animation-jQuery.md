Методы jQuery с помощью которых можно управлять видимостью HTML-элементов на странице можно разделить на 3 основные группы:

- ```show``` (показать), ```hide``` (спрятать), ```toggle``` (переключить состояние из одного положение в другое) выполняют свои действия за счёт **одновременного изменения 2 параметров**: **```размеров```** (ширины и высоты) и **```прозрачности```**.

- ```fadeIn``` (отобразить), ```fadeOut``` (исчезнуть), ```fadeToggle``` (в зависимости от текущего состояния видимости, прячет или показывает элемент), ```fadeTo``` (изменяет состояние прозрачности элемента на заданное) производят свои действия за счёт **изменения прозрачности элемента**.

- ```slideDown``` (появление элемента), ```slideUp``` (исчезновение элемента), ```slideToggle``` (отображение или скрытие элемента в зависимости от того, в каком состоянии он сейчас находится) осуществляют своё действие за счёт **изменения высоты элемента.**

### Call Options

1. ```.имяМетода([duration][,callback])``` - самый простой вызов функции. 

Можно использовать **без параметров**, **с одним параметром** (длительность анимации) **или с двумя** (первый указывает длительность анимации, а второй - **функцию, которую необходимо вызвать после окончания выполнения анимации**).

```js
// выполним плавное появление блока с идентификатором message 
// с помощью метода show (длительность анимации 1 секунда), 
// а затем скроем его (через 5 секунд после завершения анимации) 
// посредством метода hide:
$('#message').show(1000, function(){
  setTimeout(function(){
    $('#message').hide(500);
  }, 5000);
});
```

2 ```.имяМетода([duration][,easing][,callback])``` - расширенный вариант 1 способа. 

Кроме задания времени анимации и callback ф-ии, можно ещё указывать тип анимации. По умолчанию ```'swing'```, ```'linear'```.
```js
// отобразим блок (имеющий класс scrollup) на странице 
// после её прокрутки больше чем на 200px.
$(window).scroll(function() {
  if ($(this).scrollTop()>=200) {
    // длительность анимации - 'slow', тип анимации -  'linear'
    $('.scrollup').fadeIn('slow','linear');
  }
  else {
    // длительность анимации - 'fast', тип анимации -  'swing'
    $('.scrollup').fadeOut('fast','swing');
  }
});
```
3 ```.имяМетода(options)``` - универсальный вызов функции. 

Параметры в этот методе задаются в виде свойств и методов объекта (options).
```js
.fadeIn({
  имяПараметра1: значение,
  имяПараметра2: значение,
  имяПараметра3: значение,
  ...
})
// fadeIn - имя метода
```

```js
// будет скрывать элемент при клике:
$('pressme').click(function() {
  $(this).slideUp({
    duration: 'slow',
    easing: 'linear'
  });
});
```

<details> 
<summary> Базовые методы jQuery для отображения и скрытия элементов </summary> 

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Базовые методы jQuery для отображения и скрытия элементов</title>
    <!-- Bootstrap -->
    <link href="/examples/vendors/bootstrap-3.3.7/css/bootstrap.min.css" rel="stylesheet">
    <style>
        .progress-bar {
            -webkit-transition: width .2s ease;
            -moz-transition: width .2s ease;
            -o-transition: width .2s ease;
            -ms-transition: width .2s ease;
            transition: width .2s ease;
        }
    </style>
</head>
<body>

<h1 class="h3 page-header text-center">Базовые методы jQuery для отображения и скрытия элементов</h1>
<div style="text-align:center; margin: 10px 0">
    <button id="show">Show</button>
    <button id="hide">Hide</button>
    <button id="toggle">Toggle</button>
</div>
<div style="text-align:center; margin: 10px 0">
    <button id="fadein">fadeIn</button>
    <button id="fadeout">fadeOut</button>
    <button id="fadetoggle">fadeToggle</button>
    <button id="fadeto2">fadeTo 0</button>
    <button id="fadeto">fadeTo 0.5</button>
    <button id="fadeto1">fadeTo 1</button>
</div>
<div style="text-align:center; margin: 10px 0">
    <button id="slidedown">slideDown</button>
    <button id="slideup">slideUp</button>
    <button id="slidetoggle">slideToggle</button>
</div>

<div class="progress center-block" style="width: 30%">
    <div id="progress" class="progress-bar" role="progressbar" aria-valuenow="0" aria-valuemin="0" aria-valuemax="100"
         style="width: 0%;">
        60%
    </div>
</div>

<div style="width: 50%; margin: 10px auto;">
    <div id="block" style="height: 200px; background: pink;">
    </div>

    <!-- jQuery -->
    <script src="/examples/vendors/jquery/jquery-3.3.1.min.js"></script>
    <!-- Bootstrap -->
    <script src="/examples/vendors/bootstrap-3.3.7/js/bootstrap.min.js"></script>

    <script>
        $(function () {
            parameters = {
                duration: 3000,
                progress: function (animation, progress) {
                    $('#progress')
                        .width(parseInt(progress * 100) + '%')
                        .text(parseInt(progress * 100) + '%');
                },
                complete: function () {
                    $('#progress')
                        .css('width', '0%')
                        .text('0%');
                }
            }
            $('#show').click(function () {
                $('#block').show(parameters);
            });
            $('#hide').click(function () {
                $('#block').hide(parameters);
            });
            $('#toggle').click(function () {
                $('#block').toggle(parameters);
            });
            $('#fadein').click(function () {
                $('#block').fadeIn(parameters);
            });
            $('#fadeout').click(function () {
                $('#block').fadeOut(parameters);
            });
            $('#fadetoggle').click(function () {
                $('#block').fadeToggle(parameters);
            });
            $('#fadeto').click(function () {
                $('#block').fadeTo(parameters, 0.5);
            });
            $('#fadeto1').click(function () {
                $('#block').fadeTo(parameters, 1);
            });
            $('#fadeto2').click(function () {
                $('#block').fadeTo(parameters, 0);
            });
            $('#slideup').click(function () {
                $('#block').slideUp(parameters);
            });
            $('#slidedown').click(function () {
                $('#block').slideDown(parameters);
            });
            $('#slidetoggle').click(function () {
                $('#block').slideToggle(parameters);
            });
        });
    </script>


</body>
</html>
```

</details>


### Changing Opacity ```.fadeTo()``` 
Метод ```.fadeTo()``` отличается от методов ```.show()```, ```.hide```, ```.toggle```, ```.fadeIn```, ```.fadeOut()```, ```.fadeToggle()```, ```.slideDown```, ```.slideUp()``` и ```.slideToggle``` тем, что он предназначен не для скрытия или отображения элементов, а **для изменения их прозрачности**. 

Поэтому в отличие от этих методов у него есть дополнительный обязательный параметр ```opacity```. Этот параметр задаёт степень непрозрачности, который необходимо установить выбранным элементам. 

Задаётся данный параметр посредством числа от 0 до 1. Число 0 – устанавливает полную (100%) прозрачность элемента, а 1 - полную его не прозрачность. 

Кроме этого методу fadeTo в отличие методов скрытия или отображения элементов необходимо обязательно также задавать длительность выполнения анимации.

```js
// 1 вариант
.fadeTo( duration, opacity [, complete ] )
// 2 вариант
.fadeTo( duration, opacity [, easing ] [, complete ] )
```
> Метод ```.fadeTo()``` в отличие от методов скрытия и отображения элементов не может принимать в качестве значения параметра объект.

```js
// медленно изменим прозрачность текста (содержимое элемента p с классом lead) 
// при поднесении к нему курсора:
$('p.lead').hover(
  function(){
    $(this).fadeTo('slow',0.5);
  },
  function(){
    $(this).fadeTo('normal',1);
  }
);
```