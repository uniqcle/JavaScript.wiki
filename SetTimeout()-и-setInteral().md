```javascript
//Запускается 1 раз 
let timerId = setTimeout(sayHello, 3000); 
clearTimeout(timerId);

//Запускается через определенное кол-во времени
setInterval(sayHello, 3000); 

function sayHello(){
  
       console.log('Hello, world');
   
}

//Ф-ия log() рекурсивно вызывает саму себя. Для того, чтобы успела выполниться

let timerId = setTimeout(function log(){
    console.log('Hello, world!');
    setTimeout(log, 2000);
});
```