### ```keyof```

```js
//keyof
interface IUser {
	name: string; 
	age: number; 
}

type KeysOfUsers = keyof IUser; 

const key: KeysOfUsers = 'age'; 

function getValue<T, K extends keyof T>(obj: T, key: K) {
	return obj[key]
}

const user: IUser = {
	name: 'Vasya', 
	age: 30
}

const userName = getValue(user, 'name'); 
```

### ```Index Access Types```

```js
const menu = {
	analytics: {
		business: 'Для бизнеса', 
		data: 'Big Data'
	}, 
	design: {
		graphical: 'Графический'
	}
}

//T[L1] 2-й уровень Index Access Types
//L2 extended от вложенного типа T[L1]
function getMenuValue<T, L1 extends keyof T, L2 extends keyof T[L1] >(obj: T, level1: L1, level2: L2) {
	return obj[level1][level2]
}

const res = getMenuValue(menu, 'design', 'graphical')
```

<details>
<summary> обращение по индексу </summary> 

```js
interface Role{
	name: string; 
}

interface Permission {
	endDate: Date
}

interface User{
	name: string; 
	roles: Role[]; 
	permission: Permission
}

const user: User = {
	name: 'Vasya', 
	roles: [], 
	permission: {
		endDate: new Date()
	}
}
```

```js
const nameUser = user['name']; //в js по индексу
type RolesTypes = User["roles"];  //type RoleTypes = Role[]. Здесь мы работаем с типами

//если const
const roleNames = 'roles'
type RolesTypes2 = User[roleNames]//Error. Т.к работаем с const
type RolesTypes3 = User[typeof roleNames]//Получим тип. Так будет работать
type dateType = User['permission']['endDate']  //Date

//если let. либо так через строко-литеральный тип
let roleNames2: 'roles' = 'roles'; 
type RolesTypes4 = User[typeof roleNames2]; 
```

```js
//number спец.тип, который говорит, что хотим получить элемент массива
//хотим из массива вытащить тип
type roleType = User['roles'][number]

const roles1 = ['admin', 'super-user', 'user']; //string[]

//хотим создать union type среди этиз значений
const roles2 = ["admin", "super-user", "user"] as const; //readonly ["admin", "super-user", "user"]
type roles3 = typeof roles2[number]                      //"admin" | "super-user" | "user"
```

</details> 

### ```typeof```

```js
let strOrNum: string | number; 

if (Math.random() > 0.5) {
	strOrNum = 5
} else {
	strOrNum = 'str'
}

if (typeof strOrNum === 'string') {
	console.log(strOrNum) //string
} else {
	console.log(strOrNum) //number
}
// возьми тип, кот. у strOrNum
let strOrNum2: typeof strOrNum = strOrNum; 

if (typeof strOrNum2 === 'number') {
	console.log(strOrNum2);	
} else {
	console.log(strOrNum2);
}
```

<details>
<summary> совместная запись keyof typeof </summary> 

```js
const user = {
	name: 'Vasya'
}
//берем ключи от типа user
type keyofUser = keyof typeof user;  //"name"

enum Direction {
	Up, 
	Down
}

type d = keyof typeof Direction;  //"Up" | "Down"
```

</details> 

### Conditional Types

```js
type Flatten<T> = T extends any[] ? T[number] : T; 
type Str = Flatten<string[]>
type Num = Flatten<number>

const a1: Str = '123'; 
const b1: Num = 124; 
```

```js
const a: number = Math.random() > 0.5 ? 1 : 0; 

//динамическая подстановка типа в зависимости от T
interface HTTPResponse<T extends "success" | "failed"> {
  code: number;
  data1: T extends 'success' ? string : Error;
  data2: T extends "success" ? string : number;  
}

const suc: HTTPResponse<'success'> = {
	code: 200, 
	data1: 'string', 
	data2: 'string'
}

const err: HTTPResponse<'failed'> = {
	code: 404, 
	data1: new Error(), 
	data2: 404
}
```

<details>
<summary> перегрузка методов </summary> 

```js
class User {
	id: number; 
	name: string; 
}

class UserPersisted extends User{
	dbId: string
}

function getUser(id: number): User;
function getUser(dbId: string ): UserPersisted;
function getUser(dbIdOrId: string | number): User | UserPersisted{
	if (typeof dbIdOrId === 'number') {
		return new User()
	} else {
		return new UserPersisted()
	}
}

// или так
type UserOrUserPersisted<T extends string | number> = T extends number ? User : UserPersisted;
function getUser2<T extends string | number>(id: T): UserOrUserPersisted<T> {
	if (typeof id === "number") {
      return new User() as UserOrUserPersisted<T>;
    } else {
      return new UserPersisted() as UserOrUserPersisted<T>;
    }
}

const user1 = getUser2(1)
const user2 = getUser2('str')
```

```js
interface IdLabel {
	id: number
}

interface NameLabel {
	name: string
}


// function createLabel(id: number): IdLabel;
// function createLabel(name: string): NameLabel;
// function createLabel(nameOrId?: string | number): IdLabel | NameLabel;
// function createLabel(nameOrId?: string | number): IdLabel | NameLabel{
// 	if (typeof nameOrId === 'string') {
// 		return {name: 'string'};
// 	} else {
// 		return {id: 123};
// 	}
// }

// createLabel('')


type NameOrId<T extends number | string> = T extends number	? IdLabel : NameLabel; 

function createLabel<T extends number | string>(idOrName: T): NameOrId<T> {
	if (typeof idOrName === "number") {
		return { id: 1 } as NameOrId<T>; 
	} else {
		return { name: "234" } as NameOrId<T>; 
	}
}


const r1 = createLabel('typescript')
const r2 = createLabel(123)
```

```js
interface Email {
	message: string
}

interface Dog {
	bark(): void; 
}

type MessageOf<T> = T extends { message: string } ? T["message"] : never; 

type EmailMessageContents = MessageOf<Email>
type DogMessageContents = MessageOf<Dog>
```

</details> 

### ```infer```

```js
function runTransation(transaction: {
  fromTo: [string, string]
}) {
  console.log('')
}

//первый тип аргумента из ф-ии
type getFirstArg<T> = T extends (first: infer First, ...args: any[]) => any ? First : never; 

const transaction: getFirstArg<typeof runTransation> = {
  // fromTo: ['1', '2'] as [string, string]
  fromTo: ["1", "2"],
};

runTransation(transaction);
```

### ```mapped types```

```js
type Modifier = 'read' | 'write' | 'create'

type UserRoles = {
  customers?: Modifier, 
  projects?: Modifier, 
  admin?: Modifier
}

//созданный руками
type UserAccess1 = {
  customers?: boolean,
  projects?: boolean,
  admin?: boolean
}

//with map
type ModifierToAccess<Type> = {
  // +readonly [Property in keyof Type]-?: boolean  //-обязательные. + необязательные
  // +readonly [Property in keyof Type as `canAccess${string & Property}`]-?: boolean
  +readonly [Property in keyof Type as Exclude<
    `canAccess${string & Property}`,
    "canAccessadmin"
  >]-?: boolean;
};

type UserAccess2 = ModifierToAccess<UserRoles>
// type UserAccess2 = {
//   readonly customers: boolean;
//   readonly projects: boolean;
//   readonly admin: boolean;
// };


// type UserAccess2 = {
//   readonly canAccesscustomers: boolean;
//   readonly canAccessprojects: boolean;
//   readonly canAccessadmin: boolean;
// };

// type UserAccess2 = {
//   readonly canAccesscustomers: boolean;
//   readonly canAccessprojects: boolean;
// };
```

<details>
<summary> validation form </summary> 

```js
interface IForm {
  name: string; 
  password: string; 
}

const form: IForm = {
  name: 'Vasya', 
  password: '123'
}


type ValidationType<T> = {
  [Property in keyof T]: {isValid: true} | {isValid: false, errorMessage: string};
};


const formValidation: ValidationType<IForm> = {
  name: { isValid: true },
  password: { isValid: false, errorMessage: "Должен быть длинее 5 символов" },
};
```

</details> 

### template literal types

```js
type ReadOrWrite = 'read' | 'write'; 
type Bulk = 'bulk' | ''
//собираем 
type Access1 = `can${ReadOrWrite}`              //type Access = "canread" | "canwrite"
type Access2 = `can${Uppercase<ReadOrWrite>}`; //type Access2 = "canREAD" | "canWRITE"
type Access3 = `can${Capitalize<ReadOrWrite>}` //type Access3 = "canRead" | "canWrite"
type Access4 = `can${Capitalize<ReadOrWrite>}${Capitalize<Bulk>}` //type Access4 = "canRead" | "canWrite" | "canReadBulk" | "canWriteBulk"

//распаковываем
type ReadOrWriteBulk<T> = T extends `can${infer R}` ? R : never; 

type T = ReadOrWriteBulk<Access4>  //type T = "Read" | "Write" | "ReadBulk" | "WriteBulk"
```

<details> 
<summary> http response </summary> 

```js
type SuccessError = 'success' | 'error'; 

type ResponseT = {
  result: `http${Capitalize<SuccessError>}`;
};

const result: ResponseT = {
  result: 'httpError' // httpSuccess
}
```

</details> 