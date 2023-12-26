```js
interface User {
	name: string; 
	age: number
}

interface Message {
	id: number; 
	text: string; 
}

interface IState<T, U, V, K>{ }

type TState<T, U, V, K> = {}

class CState<T, U, V, K> { }

function FState<T, U, V, K>(){}

//Создаем 2 интерфейса
// interface UserState {
// 	loading: boolean; 
// 	error: Error | null; 
// 	data: User
// }

// interface MessageState {
// 	loading: boolean; 
// 	error: Error | null; 
// 	data: Message
// }

//Вместо создания 2х интерфейсов
interface State<T> {
	loading: boolean; 
	error: Error | null; 
	data: T
}

type UserState = State<User>; 
type MessageState = State<Message>; 

const messageState: MessageState = {
	loading: true, 
	error: null,
	data: {
		id: 1, text: 'Text'
	}
}
```

### ```Array<T>```

```js
//Array generic type
const list: Array<number> = [1, 2, 3]; 
```
```js
// универсальная ф-ия с точки зрения типов
function splitHalf<T>(data: Array<T>): Array<T> {
  const l = data.length / 2;
  return data.splice(0, l);
}
splitHalf([1, 2, 3, 4, 5, 6]);            //[ 1, 2, 3 ]
splitHalf<string>(["a", "b", "c", "d"]); //[ 'a', 'b' ]
```

<details>
<summary> filter by </summary> 

```js
interface IData {
	group: number; 
	name: string
}

type TKeyRecord = string | symbol | number;

const data: IData[] = [
  { group: 1, name: "a" },
  { group: 1, name: "b" },
  { group: 2, name: "c" },
];

interface IGroup<T>{
	[key: string]: T[]
}

function groupBy<T extends Record<TKeyRecord, any >>(data: T[], key: keyof T): IGroup<T> {
	return data.reduce<IGroup<T>>((map: IGroup<T>, item) => {
		const itemKey = item[key]; 
		let curElement = map[itemKey]
		if (Array.isArray(curElement)) {
			curElement.push(item)
		} else {
			curElement = [item]; 
		}
		map[itemKey] = curElement; 
		return map; 
	}, {})

}


const res = groupBy(data, 'group'); 
console.log(res)
```

</details>

### Object

```js
const check: Record<string, boolean> = {
  drive: true,
  kpp: false,
};
```
```js
async function test() {
  const a = await new Promise<number>((resolve, reject) => {
    resolve(1);
  });
}
```

### ```function<T>```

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

```js
function logMiddleWare<T>(data: T): T {
  console.log(data);
  return data;
}
const res = logMiddleWare<number>(10);
```

<details>
<summary> sorting </summary> 

```js
// Необходимо написать функцию сортировки любых
// объектов, которые имеют id по убыванию и по возрастанию

const data = [
  { id: 2, name: "Петя" },
  { id: 1, name: "Вася" },
  { id: 3, name: "Надя" },
];


interface ID {
  id: number
}

function sort<T extends ID>(data: T[], type: 'ask' | 'desc' = 'ask'): T[] {
  return data.sort((a, b) => {
    switch (type) {
      case 'ask':
        return a.id - b.id; 
      case 'desc':
        return b.id - a.id; 
    }
  })
}

console.log(sort(data, 'desc')); 
console.log(sort(data))
```

</details> 

<details> 
<summary> async json </summary> 

```js
export default {}

type TArticle = {
	userId: number, 
	id: number,
	title: string, 
	body: string
}

type GetJsonSuccess<T> = {
	res: true, 
	data: T
}

type GetJsonError = {
	res: false, 
	data: Error
}

type GetJsonResult<T> = GetJsonSuccess<T> | GetJsonError; 

async function getJSON<T>(url: string): Promise<GetJsonResult<T>> {
  try {
	  const response = await fetch(url); 

	  if (!response.ok) {
		  throw new Error(`${response.status} ${await response.text()}`)
	  }

	  return {
		  res: true, 
		  data: await response.json() as T
	  }
  } catch (e) {
	  return {
		  res: false, 
		  data: e as Error
	  }
  }
}


(async () => {
	const articleManyResponse = await getJSON<TArticle[]>(
    "https://jsonplaceholder.typicode.com/posts/"
	);
	
	if (articleManyResponse.res) {
      articleManyResponse.data.forEach((article: TArticle) => {
      console.log(article.title);
    });
	}
	
	
	const articleResponse = await getJSON<TArticle>(
      "https://jsonplaceholder.typicode.com/posts/1"
    );

      if (articleResponse.res) {
      	console.log(articleResponse.data)
      };
 
})()
```

</details> 

### ```interface```

```js
interface IPair<K, V> {
  key: K, 
  value: V
}

const pair1: IPair<string, number> = {
  key: '1', 
  value: 1
}

const pair2: IPair<number, number> = {
  key: 1,
  value: 1,
};
```

```generic by type```

```js
//generic by default
type TypeLength = {
  length: number
}

function getNameLength<T extends TypeLength>(entity: T): number {
  return entity.length; 
}

getNameLength('234'); 
getNameLength([1,2,3])
```

<details> 
<summary> interface generic </summary> 

```js
interface ILogoLine<D extends Date, T>{
  timeStampe: D, 
  data: T
}

type LogoLineType<T> = {
  timeStampe: Date; 
  data: T
}

const logLine: ILogoLine<Date, {a: number}> = {
  timeStampe: new Date(), 
  data: {
    a: 1
  }
}
```

</details> 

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

<details>
<summary> class Generic </summary> 

```js
type TUserBase = {
  id: number;
  login: string;
};

type TAdminUser = TUserBase & {
  type: "admin";
  accessLevel: number;
};

type TManagerUser = TUserBase & {
  type: "manager";
  accessLevel: number;
  roles: string[];
};

export type TClientUser = TUserBase & {
  type: "client";
};

type TUser = TAdminUser | TManagerUser | TClientUser; 
```

```js
import { TClientUser } from './literal';

export default {}

//class Storage<T extends object> {
class Storage<T extends {id: number}> {
	
	items: Array<T>; 

	constructor() {
		this.items = []
	}

	add(item: T) {
		this.items.push(item)
	}

	remove(id: number) {
		this.items = this.items.filter(i => i.id !== id)
	}

	clean() {
		this.items = []
	}
}

const usersList = new Storage<TClientUser>(); 
usersList.add({ id: 1, type: "client", login: "admin" })

const anotherList = new Storage<{ id: number }>(); 
anotherList.add({ id: 3 })
```

</details>

<details> 
<summary> Наследование в классах </summary> 

```js
class Resp<D, E>{
  data?: D; 
  error?: E; 

  constructor(data?: D, error?: E) {
    if (data) {
      this.data = data; 
    }
    if (error) {
      this.error = error; 
    }
  }
}
const resp = new Resp<string, number>('Данные'); 

//Наследоване от определенных string и number
//Доп. дженерики могут быть свободны
class HTTPResp<F> extends Resp<string, number>{
  code: F; 
  setCode(code: F) {
    this.code = code; 
  }
}

const httpResp = new HTTPResp(); 
httpResp.setCode(307)
console.log(httpResp.code)
```

</details> 
