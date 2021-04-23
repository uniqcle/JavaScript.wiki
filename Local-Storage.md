```js
//Записываем в Local Storage
localStorage.setItem("number", 1);

//Вытягиваем из Local Storage
localStorage.getItem("number"); 

//Удаляем
localStorage.removeItem("number");

//Очищаем все хранилище
localStorage.clear(); 
```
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