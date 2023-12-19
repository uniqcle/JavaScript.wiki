- [```Asserts```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#asserts)
- [```Type Guard```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#type-guard)
- [```Type Conversion```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#type-conversion)
- [```Void```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#void), [```never```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#never)
- [ ```Optional```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#optional)
- [```TYPE & Interfaces```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#type--interfaces)
- [```Interfaces```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#interfaces)
- [```Type Aliases```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#type-aliases)
- [```Literal Types```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#literal-types)
- [```Union```](https://github.com/uniqcle/JavaScript/wiki/TypeScript-Advanced-Types#union)

### Asserts

```js
//Assertions Утверждения
//Когда тип неизвестен и его задаем принудительно
const inputElement = document.querySelector('input'); 
const value1 = (inputElement as HTMLInputElement).value; 
const value2 = (<HTMLInputElement>inputElement).value; 
```

```js
/*************************************/
// В случае если ф-ия не выполняется, кидает ошибку
/*************************************/
interface User {
  name: string; 
}

const a = {}
// проверяет объект что является пользователем
assertUser(a) // если не пользователь, выкинет ошибку. 
a.name = 'Вася' // если не хотим проверкой if

// проверяет прокидывание ошибки. В рамках ts мы проверяем, 
// что объект является пользователем и если нет, выкидываем ошибку. 
function assertUser(obj: unknown): asserts obj is User {
  if (typeof obj === 'object' && !!obj && 'name' in obj) {
    return;  
  } else {
    throw new Error('Не пользватель')
  }
}
```

### Type Guard

```js
/*************************************/
// Type Guard
/*************************************/
interface User {
  name: string;
  email: string;
  login: string;
}

const user: User = {
  name: "Vasya",
  email: "vasil@ya.ru",
  login: "vasya",
}; // as User

interface Admin {
  name: string;
  role: number;
}

//1. вариант
// обычная проверка типа
function logId(id: string | number) {
  if (typeof id === 'string') {
    console.log(id)
  } else {
    console.log(id)
  }
}

//2. вариант
// ф-ия type guard с предикатом
function isString(x: string | number): x is string {
  return typeof x === 'string'
}

// через ф-ию type guard
function logId2(id: string | number) {
  if (isString(id)) {
    console.log(id);
  } else {
    console.log(id);
  }
}

// type guard пишутся обычно для более сложных случаев
function isAdmin(user: User | Admin): user is Admin{
  return 'role' in user; 
}

function isAdminAlternative(user: User | Admin): user is Admin {
  return (user as Admin).role !== undefined; 
}


function setRoleZero(user: User | Admin) {
  if (isAdmin(user)) {
    return {
      ...user, 
      role: 0
    }
  } else {
    throw new Error('Пользователь не админ')
  }
}
```

<details>
<summary> Пример TypeGuard </summary> 

```js
interface IPayment {
  sum: number;
  from: number;
  to: number;
}

interface IRequest {}

enum PaymentStatus {
  SUCCESS = "success",
  FAILED = "failed",
}

interface IDataSuccess extends IPayment {
  databaseId: number;
}

interface IPaymentRequest extends IPayment{ }

interface IDataSuccess extends IPayment{
  databaseId: number; 
}

interface IDataFailed{
  errorMessage: string; 
  errorCode: number; 
 }

interface IResponseSuccess {
    status: PaymentStatus.SUCCESS;
    data: IDataSuccess;
 }

interface IResponseFailed{
  status: PaymentStatus.FAILED; 
  data: IDataFailed; 
}

type f = (response: IResponseSuccess | IResponseFailed) => number; 

type Res = IResponseSuccess | IResponseFailed;

function isSuccess(res: Res): res is IResponseSuccess {
  if (res.status === PaymentStatus.SUCCESS) {
    return true;
  }
  return false;
}

function isFailed(res: Res): res is IResponseFailed{
  if (res.status === PaymentStatus.FAILED) return true; 
  return false; 
}


function getIdFromData(res: Res): number{
  if (isSuccess(res)) {
    return res.data.databaseId; 
  } else {
    throw new Error(res.data.errorMessage)
  }
}
```

</details> 

<details>
<summary> Type guard с предикатом </summary> 

```js
export default {};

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

type TClientUser = TUserBase & {
  type: "client";
};

type TUser = TAdminUser | TManagerUser | TClientUser; 

function loadUser(): TUser[] {
  return [
    { type: "admin", id: 1, login: "some", accessLevel: 5 }, 
    { type: "client", id: 2, login: "who" },
    {type: "manager", id: 3, login: "manager", accessLevel: 3, roles: ["1", "2"]}
  ]
}

let users = loadUser();
let uids = users.map(u => u.id); 

users.filter(u => u.type === 'manager').map(u => u.) //only i, login, type
users.filter(isManager).map(u => u.) // i, login, type, accessLevel, roles

// users.filter(u => {
//   if (u.type === 'manager') {
//     u.
//   }
// })

const u1 = users[0]; 

if (isManager(u1)) {
  u1.
}
// type guard с предикатом
function isManager(user: TUser): user is TManagerUser {
  return user.type === 'manager'
}
```

</details>

### ```Type Conversion```

```js
/*************************************/
// Приведение типов
/*************************************/
let a: number = 5; 
let b: string = a.toString(); 
let e = new String(a).valueOf(); 
let f = new Boolean(a).valueOf(); 

let c: string = 'adsf'; 
let d: number = parseInt(c); 

interface User {
  name: string; 
  email: string; 
  login: string; 
}

const user: User = {
  name: 'Vasya', 
  email: 'vasil@ya.ru', 
  login: 'vasya'
} // as User


interface Admin {
  name: string; 
  role: number; 
}

//1 вар. Лишние св-ва
const admin: Admin = {
  ...user, 
  role: 1
}

//2 вар. через ф-ию mapping. Лучше вариант!
function userToAdmin(user: User): Admin {
  return {
    name: user.name, 
    role: 1
  }
}
```

### ```Void```

```js
// ничего не возвращает
function logId(id: number | string): void {
  console.log(id)
}

// Игнорирование то, что она вовзращает
type voidFunc = () => void; 

const f: voidFunc = () => {
  return true; 
}
```

### ```never```

> недостижимый код

```js
type RouteRecordRedirect = RouteRecordBase & {
	redirect: string,
	component?: never,
	children?: never
}
```

<details>
<summary> routes </summary> 

```js
type Component = () => string
 
type RouteRecordBase = {
	path: string
}

type RouteRecordComponent = RouteRecordBase & {
	component: () => string,
	children?: RouteRecord[],
	redirect?: never
}

type RouteRecordRedirect = RouteRecordBase & {
	redirect: string,
	component?: never,
	children?: never
}

type RouteRecord = RouteRecordComponent | RouteRecordRedirect;

createRouter([
	{
		path: '/',
		component: () => 'home page',
	},
	{
		path: '/old',
		redirect: '/',
		/* component: () => 'home old' */
	},
	{
		path: '/products',
		/* redirect: '/catalog', */
		component: () => 'home old',
		children: [
			{
				path: '/',
				component: () => '1'
			}
		]
	}
])

function createRouter(routes: RouteRecord[]){
	routes
}
```

</details> 

### ```Optional```

```js
interface User {
  login: string, 
  //password?: string
  password: string | undefined
}

const user: User = {
  login: '1@a', 
  password: '123'
}

///////////////
function multiply(first: number, second?: number): number {
  if (!second) {
    return first * first; 
  }
    return first * second
}

multiply(4)

////////////////
interface UserPro {
  login: string, 
  password?: {
      type: 'string'
    }
}

function testPass(user: UserPro) {
  const t = user.password?.type; 
  //const t = user.password.type ? user.password.type : undefined; 
}
```

### ```TYPE & Interfaces```

```js
/*************************************/
// TYPE & Interfaces
/*************************************/
interface User {
  name: string
}

interface User {
  age: number
}
//merge interfaces
const user: User = {
  name: 'asdf', 
  age: 33
}

// с простыми type, c объектами interface
type ID = string | number; 

interface IID {
  ID: string | number
}
```

### ```Interfaces```

```js
interface User {
  name: string, 
  age: number, 
  skills: string[], 

  log: (id: number) => string
}

interface UserWithRole extends User{
  roleId: number
}

const user: UserWithRole = {
  name: "Andrey",
  age: 39,
  skills: ["1", "2"],
  roleId: 3, 
  log(id){
    return ''
  }
};

interface UserDic {
  [index: number]: User
}
// аналогично
type UserDic2 = {
  [index: number]: User
}
```

### ```Type Aliases```

```js
type httpMethod = 'post' | 'get'; 
function fetchWithAuth(url: string, method: httpMethod): 1 | -1 {
  return -1; 
}
fetchWithAuth('safd', 'post'); 


type User = {
  name: string, 
  age: number, 
  skills: string[]
}

type Role = {
  id: number
}

type UserWithRoleUnion = User | Role; //union
type UserWithRoleInter = User & Role; //intersection

const user: UserWithRoleUnion = {
  name: 'Andrey', 
  age: 39, 
  skills: ['1', '2']
}
```

### ```Literal Types```

```js
function fetchWithAuth(url: string, method: 'post' | 'get'): 1 | -1 {
  return 1
}

fetchWithAuth('url', 'post')
fetchWithAuth('url', 'asdf'); // error

let a: 'asdf' = 'asdf'; 
a = 'ffff';  //error

let method = 'fasdfasd'; 
fetchWithAuth('asf', method as 'post'); 
```

```js
//с помощью generic
type TypeIsNumber<T> = T extends number ? 'yes' : 'no'; 

type Type1 = TypeIsNumber<number> //yes
type Type2 = TypeIsNumber<string> //no
```
```js
//конкатенация
type TypeBrand = 'bwm' | 'volvo' | 'merc'
type TypePrice = '$100' | '$200' | '$300'

type TypeCar = `${TypeBrand} ${TypePrice}`; 

const car: TypeCar = 'bwm $100'; 
```

<details>
<summary> example literal with type guard </summary> 

```js
export default {};

type TUser = {
	id: number,
	login: string,
}

type TAdminUser = TUser & {
	type: 'admin',
	accessLevel: number
}

type TManagerUser = TUser & {
	type: 'manager',
	accessLevel: number,
	roles: string[]
}

type TClientUser = TUser & {
	type: 'client'
}

function loadUser(): TAdminUser | TManagerUser | TClientUser{
	return {	
		type: 'admin',
		id: 1,
		login: 'some',
		accessLevel: 5
	}
}

let u1 = loadUser();

if(u1.type === 'admin'){
	u1
}
```

</details> 

<details>  
<summary> routes as react </summary> 

```js
export default {};

type Component = () => string
 
type RouteRecord = {
	path?: string,
	redirect?: string,
	component?: Component,
	children?: RouteRecord[]
}

createRouter([
	{
		path: '/',
		component: () => 'home page'
	},
	{
		path: '/old',
		redirect: '/',
		component: () => 'home old'
	},
	{
		path: '/products',
		redirect: '/catalog',
		children: [
			{
				path: '/',
				component: () => '1'
			}
		]
	}
])

function createRouter(routes: RouteRecord[]){
	routes
}
```

</details>

<details>
<summary> routes as literal </summary> 

```js
export default {};

type Component = () => string
 
type RouteRecordBase = {
	path: string
}

type RouteRecordComponent = RouteRecordBase & {
	type: 'component',
	component: () => string,
	children?: RouteRecord[]
}

type RouteRecordRedirect = RouteRecordBase & {
	type: 'redirect',
	redirect: string
}

type RouteRecord = RouteRecordComponent | RouteRecordRedirect;

createRouter([
	{
		type: 'component',
		path: '/',
		component: () => 'home page'
	},
	{
		type: 'redirect',
		path: '/old',
		redirect: '/',
		/* component: () => 'home old' */
	},
	{
		type: 'redirect',
		path: '/products',
		redirect: '/catalog',
		/* children: [
			{
				path: '/',
				component: () => '1'
			}
		] */
	}
])

function createRouter(routes: RouteRecord[]){
	routes.
}
```

</details> 

### ```Union```

```js
function logId(id: string | number | boolean) {
  if (typeof id === 'string') {
    console.log(id)
  } else if (typeof id === 'number') {
    console.log(id)
  } else {
    console.log(id)
  }
}

logId('adsfsdf'); 
logId(234); 
logId(true); 

//////////////////////
function logError(err: string | string[]) {
  if (Array.isArray(err)) {
    console.log(err)
  } else {
    console.log(err)
  }
}

/////////////////////
function logObj(obj: { a: number } | { b: number }) {
  if ('a' in obj) {
    console.log(obj.a)
  } else {
    console.log(obj.b)
  }
}
```

<details>
<summary> union example </summary> 

```js
// Запрос в виде платежа
{
	"sum": 10000,
	"from": 2,
	"to": 4
}
// Ответ
{
	"status": "success",
	"data": {
		"databaseId": 567,
		"sum": 10000,
		"from": 2,
		"to": 4
	}
},
{
	"status": "failed",
	"data": {
		"errorMessage": "Недостаточно средств",
		"errorCode": 4
	}
}
```

```js
/*************************************/
// Test
/*************************************/
interface IPayment {
  sum: number;
  from: number;
  to: number;
}

interface IRequest {}

enum PaymentStatus {
  SUCCESS = "success",
  FAILED = "failed",
}

interface IDataSuccess extends IPayment {
  databaseId: number;
}

interface IDataFailed {
  errorMessage: string;
  errorCode: number;
}

//1вар.
interface IResponse {
  status: PaymentStatus;
  data: IDataSuccess | IDataFailed;
}

//2вар.
interface IResponseSuccess {
  status: PaymentStatus.SUCCESS;
  data: IDataSuccess;
}

interface IResponseFailed {
  status: PaymentStatus.FAILED;
  data: IDataFailed;
}

function get(): IResponseSuccess | IResponseFailed {}
```


</details>