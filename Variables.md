Типы данных: ```numbers```, ```strings```, ```boolean```, ```arrays```, ```objects```, ```null```, ```undefined```

### Global Scope
Scope of variables/contants detemines where variables and constants are accessable. 
```js
function start(){
    const message = 'hi'; //message is not defined 

    if(true){
        const another = 'bye'; 
        console.log(another)// good
    }
    console.log(another) //another is not defined

    for(let i = 0; i < 10; i++){
        console.log(i); //ok
    }
    console.log(i); // i is not defined
}

const message = 'hi'; // ok

console.log(message)   

start(); 
```



### ```var/let```

### Without ```''```
```js
`${name} ${lastName}`
```


