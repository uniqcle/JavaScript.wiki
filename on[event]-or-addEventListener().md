Существует 3 способа привязки обработчика к событию. 
- через код HTML (не рекомендуется использовать).
- С помощью задания элементу свойства ```on[событие]```
- С помощью метода ```addEventListener()```.

### via HTML ```on[event] = funcName()```
```js
<button onclick="myFunction()" value="Демонстрация события click">
<script>
//функция, которая будет вызываться при наступлении события click у указанного элемента
function myFunction() {
alert('Событие click');
}
</script>
```

### ```element.on[event] = funcName();```

### ```addEventListener()```

