Объект Number является объектом-обёрткой, который позволяет вам работать с числовыми значениями как с объектами. Объект Number создаётся с помощью конструктора Number().
```js
var num = Number("32");
var num = new Number(value);
```
### Методы

| Метод  |     Значение    |   
|----------|:-------------:|  
| isNaN()	| Проверяет, является ли значение числом |
| toString()	| Преобразует число в строку. |
| valueOf()	| Возвращает примитивное значение объекта.. |
| toPrecision()	| Преобразует число с общим кол-м символов |
| toFixed()	| Преобразует число с кол-м знаков после запятой |

```js
// Интернационализация чисел
const number = 23000;

const optionsRU = {
  style: "currency",
  currency: "RUB",
};
console.log(new Intl.NumberFormat("ru-RU", optionsRU).format(number)); //23 000,00 ₽

const optionsUS = {
  style: "currency",
  currency: "USD",
};
console.log(new Intl.NumberFormat("en-US", optionsUS).format(number)); //$23,000.00
console.log(new Intl.NumberFormat("ru-RU", optionsUS).format(number)); //23 000,00 $

const optionsDec = {
  style: "decimal",
};
console.log(new Intl.NumberFormat("ru-RU", optionsDec).format(number)); //23 000

const optionsPercent = {
  style: "percent",
};
console.log(new Intl.NumberFormat("ru-RU", optionsPercent).format(0.1)); //10%

const optionsUnit = {
  style: "unit",
  unit: "celsius",
};
console.log(new Intl.NumberFormat("ru-RU", optionsUnit).format(25)); //25 °C
```