```html
<!DOCTYPE html>
<html>
  <head>
  <meta charset="UTF-8">
  <title>JavaScript и jQuery - Глава 7</title>
    <link rel="stylesheet" href="css/c07.css" />
  </head>
  <body>
    <div id="page">
      <h1 id="header">Список</h1>
      <h2>Продовольственная лавка <span id="counter"></span></h2>
      <ul>
        <li id="one" class="hot"><em>свежий</em> инжир</li>
        <li id="two" class="hot">кедровые орешки</li>
        <li id="three" class="hot">пчелиный мед</li>
        <li id="four">бальзамический уксус</li>
      </ul>
      <div id="newItemButton"><button href="#" id="showForm">новый элемент</button></div>
      <form id="newItemForm">
        <input type="text" id="itemDescription" placeholder="Добавьте описание" />
        <input type="submit" id="add" value="добавить" />
      </form>
    </div>
    <script src="js/jquery-1.11.0.js"></script>
    <script src="js/example.js"></script>
  </body>
</html>
```
```js
$(function() {

  // ПОДГОТОВКА
  var $list, $newItemForm, $newItemButton;
  var item = '';                                 // Элемент является пустой строкой
  $list = $('ul');                               // Кэшируем неупорядоченный список
  $newItemForm = $('#newItemForm');              // Кэшируем форму для добавления новых элементов
  $newItemButton = $('#newItemButton');          // Кэшируем кнопку для показа формы

  $('li').hide().each(function(index) {          // Скрываем пункты списка
    $(this).delay(450 * index).fadeIn(1600);     // Затем плавно их выводим
  });

  // СЧЕТЧИК ПУНКТОВ
  function updateCount() {                       // Создаем функцию для обновления счетчика
    var items = $('li[class!=complete]').length; // Количество элементов в списке
    $('#counter').text(items);                   // Добавляется в кружок счетчика
  }
  updateCount();                                 // Вызываем функцию

  // ПОДГОТОВКА НОВЫХ ПУНКТОВ
  $newItemButton.show();                         // Показываем кнопку
  $newItemForm.hide();                           // Прячем форму
  $('#showForm').on('click', function() {        // При нажатии кнопки добавления
    $newItemButton.hide();                       // Скрываем кнопку
    $newItemForm.show();                         // Показываем форму
  });

  // ДОБАВЛЕНИЕ В СПИСОК НОВОГО ПУНКТА
  $newItemForm.on('submit', function(e) {       // При отправке нового пункта
    e.preventDefault();                         // Предотвращаем отправку формы
    var text = $('input:text').val();           // Получаем значение текстового поля
    $list.append('<li>' + text + '</li>');      // Добавляем элемент в конец списка
    $('input:text').val('');                    // Очищаем поле ввода
    updateCount();                              // Обновляем счетчик
  });
  
  // ОБРАБОТКА ЩЕЛЧКА - ИСПОЛЬЗУЕТ ДЕЛЕГИРОВАНИЕ ДЛЯ ЭЛЕМЕНТА UL
  $list.on('click', 'li', function() {
    var $this = $(this);               // Кэшируем элемент в объект jQuery
    var complete = $this.hasClass('complete');  // Является ли пункт завершенным

    if (complete === true) {           // Проверяем, завершен ли пункт
      $this.animate({                  // Если да, анимируем прозрачность + отступ
        opacity: 0.0,
        paddingLeft: '+=180'
      }, 500, 'swing', function() {    // При завершении анимации вызываем функцию обратного вызова
        $this.remove();                // Затем полностью удаляем этот пункт
      });
    } else {                           // Если нет, делаем его завершенным
      item = $this.text();             // Получаем текст из элемента списка
      $this.remove();                  // Удаляем элемент списка
      $list                            // Добавляем его в конец списка как завершенный
        .append('<li class=\"complete\">' + item + '</li>')
        .hide().fadeIn(300);           // Прячем его, чтобы плавно вывести на экран
      updateCount();                   // Обновляем счетчик
    }                                  // Конец ветки else
  });                                  // Конец обработчика событий

});
```