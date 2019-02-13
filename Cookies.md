```javascript
$(document).ready(function(){
        //Получили cookie через плагин
	let the_cookie5 = $.cookie('the_cookie5');  
        //Если куки нет, то показываем всплывашку 
            if ( the_cookie5 != 'test1')  {
               //Через сколько выводим "всплывашку"
		setTimeout(func, 60000);
			function func(){
				$('#Disclaimer').css('display', 'block');
			}       
                //Действие при клике на вслывашку. Скрываем и назначаем куки
 		$('.close').click(function(){
		
				$('#Disclaimer').css('display', 'none');

				$.cookie('the_cookie5', 'test1', { expires: 30 });
		});
 
    
    //Если куки уже стоят, то скрываем "всплывашку"
    } else {
        
        $('#Disclaimer').css('display', 'none');
 
        
    }


});
```