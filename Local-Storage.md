```js
localStorage.setItem()         // Записываем localStorage.setItem("number", 1);
localStorage.getItem()         // Вытягиваем localStorage.getItem("number");
localStorage.removeItem()      // Удаляем localStorage.removeItem("number");
localStorage.clear()           // Очищаем все хранилище

 
localStorage.setItem("name", "John");
localStorage.setItem("age", 26);
localStorage.setItem("isMarried", true);

const person = {
    name: "John",
    age: 26,
    profesion: "Programmer",
    isMarried: true
}

const fruitsArray = ["apple", "banana", "plum", "cherry", "grape"];

localStorage.setItem("array", fruitsArray);
localStorage.setItem("objectPerson", person);
```

###  Примеры работы с localStorage

```
Как сохранять данные в localStorage
Data => JSON.stringify() => localStorage
localStorage => JSON.parse() => Data
```

<details>
<summary> примеры добавления/удаления/очищения </summary>

```js
 
// Сохранение массива
const fruitsArray = ["apple", "banana", "plum", "cherry", "grape"];
localStorage.setItem("fruits", JSON.stringify(fruitsArray));

// Сохранение объекта
const person = {
    name: "John",
    age: 26,
    profesion: "Programmer",
    isMarried: true
}
localStorage.setItem("person", JSON.stringify(person));
 

// Получение массива и объекта
const jsonFromStorage = localStorage.getItem("fruits");
const arrayFruits = JSON.parse(jsonFromStorage);
console.log(arrayFruits);

const arrayFruits = JSON.parse(localStorage.getItem("fruits"));
console.log(arrayFruits);

const personFromStorage = localStorage.getItem("person");

if (personFromStorage) {
    console.log(JSON.parse(personFromStorage));
}

localStorage.clear()
```

</details>


Браузеры выделяют 5мб под localStorage. И если вы его превысите — получите исключение ```QUOTA_EXCEEDED_ERR```. Кстати, c его помощью можно проверять есть ли в вашем хранилище еще место.

```js
try {
  localStorage.setItem('ключ', 'значение');
} catch (e) {
  if (e == QUOTA_EXCEEDED_ERR) {
   alert('Превышен лимит');
  }
}
```