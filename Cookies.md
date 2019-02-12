```javascript
$(document).ready(function(){

	let the_cookie5 = $.cookie('the_cookie5');   

	//console.log(the_cookie5 );


if ( the_cookie5 != 'test1')  {

		setTimeout(func, 60000);

			function func(){
				$('#Disclaimer').css('display', 'block');
			} 
    
        

 		$('.close').click(function(){
		
				$('#Disclaimer').css('display', 'none');

				$.cookie('the_cookie5', 'test1', { expires: 30 });
		});
 
    
    
    } else {
        
        $('#Disclaimer').css('display', 'none');
 
        
    }


});
```