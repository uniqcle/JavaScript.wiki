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


