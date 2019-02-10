Работа с элементами на странице
```javascript
window.onload = function() {
    
//Получение данных со страницы
var box    = document.getElementById('box'), 
    btn    = document.getElementsByTagName('button'), 
    circle = document.getElementsByClassName('cicle'), 
    heart  = document.querySelectorAll('.heart'), 
    heart1  = document.querySelector('.heart'), 
    wrapper = document.querySelector('.wrapper');

//Меняем стили
box.style.backgroundColor = 'blue';  //Объектная модель CSS свойств
btn[1].style.borderRadius    = '100%'; 

// Проходимся по массиву элементов
//item - каждый элемент, который хотим перебрать, i - итератор (номер по порядку), hearts- сам массив, который передаем
heart.forEach( function(item, i, hearts){ 
    item.style.backgroundColor = 'green'; 
}); 

//Создаем элементы
let div = document.createElement('div'), 
    txt = document.createTextNode('Обычный текст');
//Добавляем класс div'у
div.classList.add('black');

//Добавляем HTML
box.innerHTML = '<h1>Hello, world!</h1>'; 
circle[0].textContent = 'Test'; 

//Добавляем его перед закрывающим тегом body
document.body.appendChild(div);

wrapper.appendChild(div); //Вставка div перед закрывающим wrapper
document.body.insertBefore(div, circle[1]); //Вставка div перед открывающим circle
document.body.removeChild(circle[2]); //Удалить дочерний
document.body.replaceChild(btn[2], circle[1]); //btn[2] - что ставим, circle[1] - куда ставим

}
```
