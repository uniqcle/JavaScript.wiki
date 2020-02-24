- JSON Methods ```JSON.stringify()```, ```JSON.parse()```
- JSON Placeholder 

### JSON Methods

```JSON.stringify()```

 ```JSON.parse()```


### JSON Placeholder
```https://jsonplaceholder.typicode.com/```

```js
var options = {

	width: 1356, 
	height: 960, 
	background: '#fff',
	font: {
		size: 16, 
		color: 'blue', 
	}
}

//Преобразовали объект в JSON формат
serverSide = JSON.stringify(options); 

//Обратно получили из JSON формата объект
clientSide = JSON.parse(serverSide); 
```