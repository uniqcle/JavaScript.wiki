### ```setTimeout()```/```setInterval()```

### Callback
```js
	function getPosts(cb){
 		var xhr = new XMLHttpRequest(); 
		xhr.open('GET', 'https://jsonplaceholder.typicode.com/posts'); 
		xhr.send();
		xhr.onload = function(e){
			var response = JSON.parse(xhr.response); 
			cb( response );
		}
 	}

 	var btn = document.getElementById('getData');
	btn.addEventListener('click', e =>{
		getPosts(response => {
			console.log(response);
		});
	} );
```