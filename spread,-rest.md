## Array/Object Destructuring ```...spread```, ```...rest```

```Деструктуризация (destructuring assignment)``` – особый синтаксис присваивания, при котором можно присвоить массив или объект сразу нескольким переменным. 

```js
// ES5
var johnES5 = ["John", 26];
var nameES5 = johnES5[0];
var ageES5 = johnES5[1];
console.log(nameES5, ageES5);

// ES6
// const johnES6 = ["John", 26];
// const [nameES6, ageES6] = johnES6;

const [nameES6, ageES6] = ["John", 26];
console.log(nameES6, ageES6);
 

// ----------------------- Object example -----------------------
 
const obj = {
    firstName: "John",
    secondName: "Smith"
}
// const { firstName, secondName } = obj;
// console.log(firstName, secondName);

const { firstName: name, secondName: second } = obj;
console.log(name, second);
 

// --------------------- Function example ---------------------
function isFullAgeFunc(yearOfBirth) {
    const age = 2020 - yearOfBirth; // 22
    const isFullAge = age >= 18; // true
    return [age, isFullAge];
}
const [age, isFullAge] = isFullAgeFunc(1992);
console.log(age, isFullAge);

// Выводы:
// 1) Деструктуризация позволяет быстро создать переменные на основе массива ил объекта
// 2) Для работы с массивом используем квадратные скобки [], для работы с объектом фигурные {}
// 3) При работе с объектом по умолчнию используем те же названия свойств что и в объекте
// 4) Если из объекта надо создать переменные с другими именами, то задаем их в виде { objectPropertyName: newVariableName }
```

> Variable Destructuring

```js
let a = 13; 
let b = 27; 

[a, b] = [b, a]; 
console.log(a, b) //27 13 Раньше чтобы поменять переменные нужна была 3-яя
```

> Array Destructuring

```js
let [age, height, grade] = [16, 178, 10]; 

console.log(age);  //16
console.log(height); //170
console.log(grade); //[ 'adf', 'zzz', 123 ]
```

<details>
<summary>rest example</summary>

```js
const alphabet = ['A', 'B', 'C', 'D', 'E', 'F']; 
const numbers = ['1', '2', '3', '4', '5', '6']; 

//deprecated old
// const a = alphabet[0]; 
// const b = alphabet[1]; 

//new
const [a, b, c, ...rest] = alphabet; 

console.log(a, b, c, rest); //A B C [ 'D', 'E', 'F' ]
```

</details>


<details>
<summary>Combine arrays</summary>

```js
//const newArr = alphabet.concat(numbers);  //deprecated
const newArr = [...alphabet, ...numbers];

console.log(newArr); //['A', 'B', 'C', 'D', 'E', 'F', '1', '2', '3', '4', '5', '6' ]
```

</details>

<details>
<summary>Destructuring in functions</summary>

```js
function sumAndMultiply(a,b){
    return [a+b, a*b ]
}

const [sum, multiply, division = 'no division'] = sumAndMultiply(2,3); 

console.log(sum, multiply, division); //5 6 no division
```

</details>

> Object Destructuring

```js
const objForDestruct = {name : "Player1", x: 50, y: 40} 
const {name: playerName, x: playerX, y: playerY} = {name : "Player1", x: 50, y: 40}; 

console.log( playerName, playerX, playerY ) //Player1 50 40
```

<details>
<summary>Destructuring in objects</summary>

```js
const personOne = {
    name: 'Kyle', 
    age: 24, 
    address: {
        city: 'Somewhere', 
        state: 'One of them'
    }
}

const personTwo = {
    name: 'Sally', 
    age: 32, 
    favoriteFood: 'lemon', 
    address: {
        city: 'Somewhere else', 
        state: 'Another one of them'
    }
}

const {name: firstName, age, favoriteFood = 'Rice', ...rest} = personOne; 
const {name: secondName, address: {city} } = personTwo

console.log(firstName, age, favoriteFood, rest); //Sally 32 lemon { address: { city: 'Somewhere else', state: 'Another one of them' } }
console.log(secondName, city) //Sally Somewhere else
```

</details>

<details>
<summary>Combining objects</summary>

```js
const personOne = {
    name: 'Kyle', 
}

const personTwo = {
    name: 'Sally', 
    age: 32, 
    favoriteFood: 'lemon', 
    address: {
        city: 'Somewhere else', 
        state: 'Another one of them'
    }
}


const personThree = {...personOne, ...personTwo}

// {
//     name: 'Sally',
//     age: 32,
//     favoriteFood: 'lemon',
//     address: { city: 'Somewhere else', state: 'Another one of them' }
//   }
```

</details>

<details>
<summary>Desctructing objects in functions </summary>

```js

const personTwo = {
    name: 'Sally', 
    age: 32, 
    favoriteFood: 'lemon', 
    address: {
        city: 'Somewhere else', 
        state: 'Another one of them'
    }
}

//without Destructuring
function printUser(user){
    console.log( `Name is : ${user.name}. Age is ${user.age}. Food is ${user.favoriteFood}`); 
}

printUser(personTwo); //Name is : Sally. Age is 32. Food is lemon

//Desctructing
function printUser({name, age, favoriteFood}){
    console.log( `Name is : ${name}. Age is ${age}. Food is ${favoriteFood}`);
}
    
printUser(personTwo); //Name is : Sally. Age is 32. Food is lemon
```

</details>

### Getters/Setters Methods

```js
const person = {
    name: 'Andrey', 
    lastName: 'Anuchkin', 
    fullName: function(){
        return this.name + ' ' + this.lastName
    }, 
    get fullNameSample() { //ES 6
        return this.name + ' ' + this.lastName; 
    }, 
    set fullNameSample(value){
        const parts = value.split(' '); 
        this.name = parts[0]; 
        this.lastName = parts[1]
    }
}; 

console.log( `${person.name} ${person.lastName}`); 

person.fullNameSample = 'John Doe'; // set

console.log (person.fullNameSample );  // get
```
