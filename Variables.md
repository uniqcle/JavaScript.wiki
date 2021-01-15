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
> local constants precedence over global constant. Avoid global constants 

```js
const color = 'red' //global scope

function start(){
    const message = 'hi'; 
    const color = 'blue'; // local constants precedence over global constant
    console.log(color)
}

function end(){
    const message = 'bye'
}

start(); 
```

### ```var/let```

```let``` is accessible of ```{}```, ```for```, ```if``````. It's limited to the function in which it's defined. 
```
var => function-scoped variables
let, const => block-scoped variables
```
```var``` is attached to the window object if it is global variable. If the third party library uses the same name that variable can override your variable. 


### Without ```''```
```js
`${name} ${lastName}`
```


