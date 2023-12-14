```js
//Generic или общие типы, т.е обозначение типов в общем виде
//Example of using any. On executing stage
const getter = (data: any): any => data; 
getter(10).length;    //undefined
getter('test').length //4


//Using of generic type
//ES6 syntax
const getter = <T>(data: T): T => data; 

//ES5
function getter<T>(data: T): T {
  return data; 
}

//Defining issue immediately. On the write code state
const getter = <T>(data: T): T => data; 
getter(10).length;    //Property 'length' does not exist on type '10'.
getter('test').length //4

//Define type in function calling
getter<number>(10).length;    //Property 'length' does not exist on type '10'.
getter<string>('test').length; //4
```

### ```Array<T>```

```js
//Array generic type
const list: Array<number> = [1, 2, 3]; 
```

### ```class<T>```

```js
//Simple class example
class User{
  constructor(public name: string, public age: number) { }
  
  public getPass(): string{
    return `${this.name}${this.age}`
  }
}
```
```js
//Generic class
class User<T>{
  constructor(public name: T, public age: T) { }
  
  public getPass(): string{
    return `${this.name}${this.age}`
  }
}
//в обоих случаях передаем данные обоих типов
const user1 = new User('Vasya', '40'); 
const user2 = new User(123, 40); 
```
```js
//Specify generic type 'K' with key-word 'extends'
class User<T, K extends number>{
  constructor(public name: T, public age: K) { }
  
  public getPass(): string{
    return `${this.name}${this.age}`
  }

  public getSecret(): number{
    return this.age**2    //age must be a number
  }
}
//в обоих случаях передаем данные обоих типов
const user1 = new User('Vasya', 40); 
const user2 = new User('Petya', 40); 
```