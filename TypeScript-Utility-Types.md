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
