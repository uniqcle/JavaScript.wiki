- [```Enum```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Basic-Types#enum)
- [```readonly```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Basic-Types#readonly)
- [```tuple```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Basic-Types#tuple)
- [```arrays```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Basic-Types#arrays)
- [```object```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Basic-Types#objects)
- [```class```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Basic-Types#class)
- [```functions```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Basic-Types#functions)
- [```number, string, boolean```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Basic-Types#number-string-boolean)


### ```Enum```

```js
enum EnumRoles{
  ADMIN = 7, 
  GUEST = 9, 
  USER = 12
}

const enum EnumColors {
  pink, 
  green, 
  black
}

interface IUser {
  role: EnumRoles, 
  color: EnumColors
}

const user: IUser = {
  role: EnumRoles.ADMIN, 
  color: EnumColors.black  //2
}

//reverse mapping
console.log(EnumRoles[7]) //ADMIN
```

<details>
<summary> Вычисляемые enum </summary> 

```js
enum StatusCode {
	SUCCESS = 1, 
	IN_PROCESS = 2, 
	FAILED = 3
}

const res = {
	message: 'Платеж успешен', 
	statusCode: StatusCode.SUCCESS
}

// 1 - успех
// 'p' - в процессе
// 'f' - отклонен

if (res.statusCode === StatusCode.SUCCESS) {}

function action(status: StatusCode) {}

action(StatusCode.SUCCESS)

// вычисляемые enum 
function compute() {
	return 3
}

enum Roles {
	ADMIN = 1, 
	USER = compute()
}

```

</details> 

### ```readonly```
```js
const numbers: ReadonlyArray<number> = [1, 2, 3]; 
```

```js
const skill: readonly [number, string] = [1, 'DevOps'];
skill[0] = 2; //error

const skills: readonly string[] = ['Dev', 'DevOps'];
const skills: ReadonlyArray<string> = ["Dev", "DevOps"];
skills[0] = 'Testing' //error
```

### ```tuple```

```js
type TypeArray = [number, string, null]; 
const newArr: TypeArray = [1, '2', null]; 
```

```js
const skills: [number, string] = [1, "Dev"];
// const id = skills[0];
// const skillName = skills[1]

const [id, skillName] = skills;
const array: [number, string, ...boolean[] ] = [1, 'DevOps', true, true, true]
```

### ```arrays```

```js
const skills: string[] = ['Dev', 'DevOps', 'Testing'];
const skills: Array<string> = ["Dev", "DevOps", "Testing"];

for (const skill of skills) {
  console.log(skill.toLocaleLowerCase());
}

const res = skills
	.filter((s: string) => s !== 'DevOps')
	.map(s => s + '! ')

	console.log(res)
```

### ```object```

```js
let info: {
  officeId: number;
  isOpened: boolean;
  contacts: {
    phone: string;
    email: string;
    address: {
      city: string;
    };
  };
} = {
  officeId: 45,
  isOpened: false,
  contacts: {
    phone: "+79100000000",
    email: "my@email.ru",
    address: {
      city: "Москва",
    },
  },
};

const user = {
	firstname: 'Андрей',
	surname: 'Анучкин',
	city: 'Новосибирск',
	age: 39
}

function getFullName(user: {firstname: string, surname: string}): string {
	return `${user.firstname} ${user.surname}`;
}

console.log(getFullName(user))
```

### ```class```

```js
class Car{
  name: string; 
  price: number; 
  constructor(name: string, price: number) {
    this.name = name; 
    this.price = price; 
  }
  protected getInfo(): string{
    return `${this.name} = ${this.price}`
  }
}

class MiniCar extends Car {
  constructor(name: string, price: number) {
    super(name, price); 
  }
  public getMiniInfo() {
    this.getInfo(); 
  }
}

new MiniCar('BMW', 1000).getMiniInfo(); 
```

### ```functions```

```js
//usual function
type TypeUniqcleReturn = {
  name: string
}
function getChannel(name: string): TypeUniqcleReturn {
  return { name };
}
```
```js
//arrow function
type TypeUniqcleReturn = {
  name: string
} 
const getChannel = (name: string): TypeUniqcleReturn  => {
  return {name}
}; 
```
```js
//minify arrow function
type TypeUniqcleReturn = {
  name: string
}

type TypeUniqcleFunction = (name: string) => TypeUniqcleReturn; 

const getUniqcleFunction: TypeUniqcleFunction = (name) => {
  return {name}
}
```

### ```number, string, boolean```

```js
let revenue: number = 1000;
let bonus: number = 500;
let c: string = 'string';
let d: boolean = true;

const getNumbers = (...numbers: number[]) => {
  return numbers; 
}
```