```js
interface ICarCreate extends Omit<ICar, 'id'> {} //Omit - пропускать
interface ICarId extends Pick<ICar, 'id'>{ }     //Pick 

interface IOptionalCar extends Partial<ICar>{ }  //Partical все свойства необязательные 
interface IRequiredCar extends Required<ICar>{}  //Required Делает все поля обязательным
interface IReadonlyCar extends Readonly<ICar>{ } //Readonly все полня только для чтения

type TypeCarRecord = Record<'name' | 'price', string | number> //Record для создания своего нового типа

type TypeGetName = () => string;                //Return Type тип возвращаемого значения
type Return = ReturnType<TypeGetName>

type Any = Extract<'max' | 'andrey', 'andrey' | 'misha'>
type Ex = Exclude<"max" | "andrey", "andrey" | "misha">
type NotNull = NonNullable<string | number | null | undefined>
```

```js
interface ICar {
  id: number; 
  name: string; 
  price: number; 
  yearBuild: number; 
}
```

### ```Omit```

```js
//Omit - пропускать
interface PaymentPersistent {
  id: number; 
  sum: number; 
  from: string; 
  to: string; 
}
//выбрасываем ненужные ключи
type Payment = Omit<PaymentPersistent, 'id'>

// type Payment = {
//   sum: number;
//   from: string;
//   to: string;
// };
```

### ```Pick```

```js
type PaymentRequisits = Pick<Payment, 'from' | 'to'>

// type PaymentRequisits = {
//   from: string;
//   to: string;
// };
```

### ```Partial```

```js
//Partical все свойства необязательные 
interface IOptionalCar extends Partial<ICar>{ }
const carPart: IOptionalCar = {}
```

### ```Required```

```js
//Required Делает все поля обязательным
interface IRequiredCar extends Required<ICar>{}
```

### ```Readonly```

```js
//Readonly все полня только для чтения
interface IReadonlyCar extends Readonly<ICar>{ }
const carReadOnly: IReadonlyCar = {
  id: 1, 
  name: 'Volvo', 
  price: 1000, 
  yearBuild: 1994
}
```

### ```Record```

```js
//Record для создания своего нового типа
type TypeCarRecord = Record<'name' | 'price', string | number>
const carRecord: TypeCarRecord = {
  name: 'Volvo', 
  price: 10000
}
```

```js
interface IData {
	group: number; 
	name: string
}

type TKeyRecord = string ;
type TRecord = Record<TKeyRecord, IData[]>

const x: TRecord =  {
	'1': [ { group: 1, name: 'a' }, { group: 1, name: 'b' } ],
	'2': [ { group: 2, name: 'c' } ]
}
```

### ```Return Type```

```js
//Return Type тип возвращаемого значения
class User {
  constructor(public id: number, public name: string){}
}

function getData(id: number): User {
  return new User(id, 'Vasya')
}

type RT1 = ReturnType<typeof getData> //type RT = User
type RT2 = ReturnType<() => void>    //type RT2 = void
type RT3 = ReturnType<<T>() => T>    // type RT3 = unknown
type RT4 = ReturnType<<T extends string>() => T>    // type RT4 = string

type PT = Parameters<typeof getData> //type PT = [id: number]
type first = PT[0]                   //type first = number

type CP = ConstructorParameters<typeof User> //type CP = [id: number, name: string]
```

### ```Exclude<UnionType, ExcludedMembers>```

```js
//Exclude<T, U> Создает тип, исключае все типы, которые передаются вторым аргументом
type T0 = Exclude<"a" | "b" | "c", "a">;  //type T0 = "b" | "c"
type T1 = Exclude<"a" | "b" | "c", "a" | "b">;  //type T1 = "c"
type T2 = Exclude<string | number | (() => void), Function>;  //type T2 = string | number
```

```js
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; x: number }
  | { kind: "triangle"; x: number; y: number };

type T3 = Exclude<Shape, { kind: "circle" }>;
// type T3 =
//   | {
//       kind: "square";
//       x: number;
//     }
//   | {
//       kind: "triangle";
//       x: number;
//       y: number;
// 	};
```

```js
type Ex = Exclude<"max" | "andrey", "andrey" | "misha">
type NotNull = NonNullable<string | number | null | undefined>
```

```js
//Вытаскивание к-л части
type ExtractEx = Extract<'from' | 'to' | Payment, string> //type ExtractEx = "from" | "to"
```

### ```Awaited```

```js
type A = Promise<string>           //type A = Promise<string>
type A1 = Awaited<Promise<string>> //type A1 = string
type A2 = Awaited<Promise<Promise<string>>> //type A2 = string
```

```js
//кейс
interface IMenu {
  name: string; 
  url: string
}

async function getMenu(): Promise<IMenu[]> {
  return [{name: 'Analytics', url: 'analytics'}]
}

type RT = Awaited<ReturnType<typeof getMenu>> //type RT = IMenu[]
```