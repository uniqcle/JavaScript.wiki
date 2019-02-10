#### Работа с элементами на странице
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
#### События
```javascript
var btn = document.getElementsByTagName('button'); 

btn[0].onclick = function(){
    alert('Вы опять нажали первую кнопку');
}
//В этом случае новая ф-ия затирает старую
btn[0].onclick = function(){
    alert('Вы опять нажали первую кнопку');
}
//Не затирает ф-ию, а идет одна за другой
btn[1].addEventListener('click', function(){
    alert('Вы нажали вторую кнопку');  
    alert('Вы опять нажали первую кнопку'); //В этом случае ф-ия идет одна за другой
}); 
//или так
btn[2].addEventListener('click', function(){
    alert('Вы нажали 3-юю кнопку'); 
}); 
btn[2].addEventListener('click', function(){
    alert('Вы опять нажали 3-юю кнопку'); 
}); 
```
```javascript

var btn = document.querySelectorAll('button')
    link = document.querySelector('a'); 

btn[0].addEventListener('click', function(event){
    console.log('Произошло событие '+ event.type + ' по объекту ' + event.target);
}); 

btn[1].addEventListener('click', function(e){
    var target = e.target; //Получили элемент с которым произошло событие
    target.style.display = "none"; //Назначили ему стили
    console.log('Произошло событие ' + e.type);
}); 

link.addEventListener('click', function(event){
    event.preventDefault();
    console.log('Произошло событие '+ event.type + 'по объекту ' + event.target);
}); 

btn.forEach(function(item){
    item.addEventListener('mouseleave', function(event){
        console.log('Вышли'); 
    });
}); 
```