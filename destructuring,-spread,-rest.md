## destructuring 

```destructuring``` – синтаксис присваивания, при котором можно присвоить массив или объект сразу нескольким переменным. 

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
// 4) Если из объекта надо создать переменные с другими именами, 
// то задаем их в виде { objectPropertyName: newVariableName }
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


### ```spread```

```js
// Преобразует массив с значениями в аргументы, в вызове функции.
// spread описывается в вызове ф-ии
// ----------------------------- ES5 -----------------------------

// Есть массив с числами, надо посчитать сумму всех элементов массива
var numbers = [18, 30, 12, 21];

// Есть функция которая принимает 4 значения и возвращает их сумму
function calcSum(a, b, c, d) {
    return a + b + c + d;
}

// Как запустить функцию calcSum() для массива numbers
// ES5
var sumES5 = calcSum.apply(null, numbers);
console.log(sumES5); // 81

// ----------------------------- ES6 -----------------------------

var numbers = [18, 30, 12, 21];
function calcSum(a, b, c, d) {
    return a + b + c + d;
}

const sumES6 = calcSum(...numbers);
console.log(sumES6); // 81


// ---------------- Spread - объединение массивов ----------------

const familySmith = ["John", "Jane", "Mark"];
const familyMiller = ["Mary", "Bob", "Ann"];
const bigFamily = [...familySmith, "Emily", ...familyMiller];
console.log(bigFamily);


// ----------------------- Пример с нодами -----------------------

const header = document.querySelector("h1");
const boxes = document.querySelectorAll(".box");
const allElements = [header, ...boxes];
console.log(allElements);
```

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

### ```rest```

```js
// Принимает одиночные аргументы функции и трансформирует их в массив
// rest описывается в объявлении ф-ии
// -------------------------------------------------------
 
// ES5
function isFullAgeES5(){
    console.log(arguments);
    var argsArray = Array.prototype.slice.call(arguments);
    console.log(argsArray);

    argsArray.forEach(function(item){
        console.log(2020 - item >= 18);
    })

}
isFullAgeES5(1990, 1999, 1965);
isFullAgeES5(1990, 1999, 1965, 2016, 1987);
 

 
// ES6
function isFullAgeES6 (...years){
    console.log(years); // []
    years.forEach(item=>console.log(2020 - item >= 18))
}

isFullAgeES6(1990, 1999, 1965);
isFullAgeES6(1990, 1999, 1965, 2016, 1987);
 

// Пример 02. Массив и отдельные аргументы  -----------------------

// ES5
function isFullAgeES5(limit) {
    console.log(arguments);
    var argsArray = Array.prototype.slice.call(arguments, 1);
    console.log(argsArray);

    argsArray.forEach(function (item) {
        console.log(2020 - item >= limit);
    })

}
isFullAgeES5(18, 1990, 1999, 1965);


// ES6
function isFullAgeES6(limit, ...years) {
    console.log(years);
    years.forEach(item => console.log(2020 - item >= limit))
}

isFullAgeES6(24, 1990, 1999, 1965);
```
