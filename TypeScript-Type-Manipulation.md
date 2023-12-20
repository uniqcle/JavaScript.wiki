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
