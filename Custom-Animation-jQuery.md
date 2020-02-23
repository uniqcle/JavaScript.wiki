```.delay()```, ```.stop()```, ```.animate()```

#### ```.animate()```
Позволяет выполнить пользовательскую анимацию, основанную на изменении CSS свойств для выбранных элементов. Большинство не числовых свойств не могут быть анимированы при помощи базового функционала jQuery (Например ```width```, ```height``` или ```left``` могут быть анимированы, но ```background-color``` не может, за исключением использования плагина ```jQuery.Color```). 

```$( selector ).animate( { properties }, duration, easing, complete ) ```

```$( selector ).animate( { properties }, { options } )```

```js
$( document ).ready(function(){
	  $( ".start" ).click(function(){  
	    $( "div" ).animate({
	      width: "90%", // ширина элемента
	      opacity: 0.5, // прозрачность элемента
	      height: "150px", // высота элемента
	      fontSize: "2em", // размер шрифта элемента
	      borderWidth: "5px" // ширина границ элемента
	    });
	  });
	});
```
```js
$( document ).ready(function(){
	  $( ".start" ).click(function(){  
	    $( "div" ).animate({
	      width: "90%", // ширина элемента
	      opacity: 0.5, // прозрачность элемента
	      height: "150px", // высота элемента
	      fontSize: "2em", // размер шрифта элемента
	      borderWidth: "5px" // ширина границ элемента
	    }, 1500, "linear", function(){
	      $( this ).text("Thats all folks!").css("color", "green");	 
	    });
	  });
	});
```
```js
$( document ).ready(function(){
	  $( ".start" ).click(function(){  
	    $( "div" ).animate({
	      width: "90%", // ширина элемента
	      opacity: 0.5, // прозрачность элемента
	      height: "150px", // высота элемента
	      fontSize: "2em", // размер шрифта элемента
	      borderWidth: "5px" // ширина границ элемента
	    }, {
	      duration: 1500, // продолжительность анимации
	      easing: "linear", // скорость анимации
	      complete: function(){ // callback
	        $(".status").text("Анимация завершена");
	      },
	      queue: false // не ставим в очередь
	    });
	  });
	});
```