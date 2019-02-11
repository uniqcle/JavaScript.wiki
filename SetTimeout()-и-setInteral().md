```javascript
//Запускается 1 раз 
let timerId = setTimeout(sayHello, 3000); 
clearTimeout(timerId);

//Запускается через определенное кол-во времени
setInterval(sayHello, 3000); 

function sayHello(){
  
       console.log('Hello, world');
   
}
```