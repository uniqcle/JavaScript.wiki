```js
//  new RegExp('pattern', 'flag')
// /pattern/f

// Поиск
const ans = 'Andre';
const reg = /An/i;          // регулярка

// flags
// i ищем вне зависимости от регистра
// g пытаемся найти неск. вхождений
// m включает многострочный режим

console.log(ans.search(reg))  // показывает первое совпадение. Не ищет по флагу g. 0
console.log(ans.match(reg))   // показывает все совпадение. ['An', index: 0, input: 'Andre', groups: undefined]

// Замена
//что заменяем, на что заменяем
console.log(ans.replace(/./g, '*'))

// тестирование есть ли в данной регурке что-нибудь
const ans = 'Andre';
const regul = /n/ig;
regul.test(ans)      // true/false

```



```abc…```	Letters

```123…```	Digits

```\d```Any Digit

```\D``` Any Non-digit character

```.```Любой символ

```\.```	Экранирование точки

```[abc]```	Only a, b, or c

```[^abc]```	Not a, b, nor c

```[a-z]```	Символы от А до Z

```[0-9]```	Числа от 0 до 9

```\w```	Любой буквенно-цифровой символ. Только цифры и буквы

```\W```	Любой не буквенно-цифровой символ. Пунктуация

```\b```    Граница между словами

```{m}```	m Repetitions

```{m,n}```	m to n Repetitions

``` * ```	Zero or more repetitions

```+```	One or more repetitions

```?```	Необязательный символ

```\s```	Any Whitespace

```\S```	Any Non-whitespace character

```^…$```	Начало и конец

```(…)```	Capture Group

```(a(bc))```Capture Sub-group

```(.*)```	Capture all

```(abc|def)```	Matches abc or def

### Services 

```https://regexr.com/```

```https://regex101.com/```

```https://ru.functions-online.com/preg_match.html```