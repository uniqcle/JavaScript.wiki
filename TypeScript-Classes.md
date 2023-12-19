- [overload](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Classes#overload-constructor--methods)
- [```this```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Classes#typing-this)
- [```absctract```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Classes#absctract)

### Overload constructor / methods

```js
/*************************************/
//перегрузка конструктора
/*************************************/
class User {
  name: string;
  age: number; 

  constructor();                           //1
  constructor(name: string);               //2
  constructor(age: number);                //3
  constructor(name?: string, age?: number) //4
  constructor(ageOrName?: string | number, age?: number) {
    if (typeof ageOrName === 'string') {
      this.name = ageOrName;
    } else if (typeof ageOrName === 'number') {
      this.age = ageOrName; 
    }
    if (typeof age === 'number') {
      this.age = age; 
    }
    
  }
}

const user1 = new User(); 
const user2 = new User('Vasya'); 
const user3 = new User(39)
const user4 = new User('Vasya', 39)
```

<details>
<summary> example classes </summary> 

```js
// Simple class example
class User {

}

// Class types
class User {
    
    name: string;
    age: number;
    nickName: string;

}

// Class types, including constructor
class User {
    
    name: string;
    age: number;
    nickName: string;

    constructor(name: string, age: number, nickName: string) {
        this.name = name;
        this.age = age;
        this.nickName = nickName;
    }

}

const yauhen = new User('Yauhen', 31, 'webDev');

yauhen;	// { name: "Yauhen", age: 31, nickName: "webDev" }

// Class types modificators
class User {

    public name: string;
  	private nickName: string;
    protected age: number;
    readonly pass: number;

    constructor(name: string, age: number, nickName: string, pass: number) {
        this.name = name;
        this.age = age;
        this.nickName = nickName;
        this.pass = pass;
    }

}

const yauhen = new User('Yauhen', 31, 'webDev', 123);

yauhen.name;	    // "Yauhen"
yauhen.nickName;  // Prop 'nickName' is private and only accessible within class 'User'
yauhen.age;		    // Prop 'age' is protected and only accessible within class 'User' and its subclasses
yauhen.pass = 42; // Cannot assign to 'pass' because it is a read-only property

// Class default properties
class User {

    name: string;
    age: number = 20;
    nickName: string = 'webDev';

    constructor(name: string) {
        this.name = name;
    }

}

const user = new User('Yauhen');

user;   // { name: "Yauhen", age: 20, nickName: "webDev" }

// Class default properties (example)
class User {

    name: string;
    age: number = 20;
    nickName: string = 'webDev';

    constructor(name: string) {
        this.name = name;
    }
    
    getPass(): string {
        return `${this.nickName}${this.age}`;
    }

}

const user = new User('Yauhen');

user.getPass(); // "webDev20"

// Minimization of Class properties
class User {

    constructor(
        public name: string,
        public age: number,
        public nickName: string,
        public pass: number
    ) {}

}

// Try to change private property
class User {

    private age: number = 20;

    constructor(public name: string) {}
}

const yauhen = new User('Yauhen');

yauhen.age = 30;	// Property 'age' is private and only accessible within class 'User'

// Get access to private property
class User {

    private age: number = 20;

    constructor(public name: string) {}

    setAge(age: number) {
        this.age = age;
    }

    set myAge(age: number) {
        this.age = age;
    }
}

const yauhen = new User('Yauhen');

yauhen.setAge(30);	// 30
yauhen.myAge = 31;	// 31
```

</details>


```js
/*************************************/
// перегрузка методов
/*************************************/
class User {
  skills: string[];

  constructor();
  constructor(name: string);
  constructor(name?: string) {
    if(typeof name == 'string')  this.name = name;
  }

  addSkills(skill: string): void;
  addSkills(skills: string[]): void;

  addSkills(skillOrSkills: string | string[]): void {
    if (typeof skillOrSkills == "string") {
      this.skills.push(skillOrSkills);
    } else {
      this.skills.concat(skillOrSkills);
    }
  }
}

const user = new User('Vasya'); 
user.addSkills('Javascript'); 

const users2 = new User(); 
users2.addSkills(["react", "DevOps"]);
```

<details>
<summary> перегрузка ф-ий </summary> 

```js
function run(dist: string): string; 
function run(dist: number): number; 
function run(dist: string | number): string | number{
  if (typeof dist == 'string') {
    return ''; 
  } else {
    return 1; 
  }
}
run(10); 
run('10'); 
```

```js
function getCar(name: string): string; 
function getCar(name: string, price?: number): string; 

function getCar(name: string, price?: number): string {
  return price ? `Название ${name}, цена ${price}` : `Название ${name}`
}

const car1 = getCar('bwm'); 
const car2 = getCar('volvo', 1000); 
```

</details>

### Typing ```this```

```js
class UserBuilder {
  name: string; 

  setName(name: string): this {
    this.name = name; 
    return this; 
  }

  isAdmin(): this is AdminBuilder {
    return this instanceof AdminBuilder; 
  }
}


class AdminBuilder extends UserBuilder{
  roles: string[]; 

}

const user = new UserBuilder().setName('Vasya'); 
const admin = new AdminBuilder().setName('Petya'); 

console.log(user)
console.log(admin)

let access: UserBuilder | AdminBuilder = new UserBuilder(); 

if (access.isAdmin()) {
  console.log(access);
} else {
  console.log(access);
}
```

### ```absctract```

```js
abstract class Controller{
  abstract handle(req: any): void; 

  //может быть реализация, в отличие от интерфейсов
  handleWithLogs(req: any) {
    console.log('start'); 
    this.handle(req);  //у наследника он может быть реализован
    console.log('end')
  }
}
//сделали базу Controller, а затем наслаиваем в виде
//конкретной реализации
class UserController extends Controller{
  handle(req: any): void {
    console.log(req)
  }
}

//new Controller(); //error Cannot create an instance of an abstract class.
new UserController().handleWithLogs('request'); 
```