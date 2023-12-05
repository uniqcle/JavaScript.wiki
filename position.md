### Свойства узлов

* ```nextSibling``` - для перемещения слева направо, т.е. к следующему соседу (сиблингу). 
* ```previousSibling``` - для перемещения справа налево, т.е. к предыдущему соседу (сиблингу). 
* ```children``` (возвращает коллекцию дочерних элементов (детей));
* ```firstElementChild``` (возвращает первый дочерний узел-элемент);
* ```lastElementChild``` (возвращает последний дочерний узел-элемент);
* ```parentElement``` (родительский узел-элемент);
* ```nextElementSibling``` (следующий соседний узел-элемент);
* ```previousElementSibling``` (предыдущий соседний узел-элемент).

### Визуальное положение элементов

```js
const generateBtn = document.querySelector("#generate");

function generateHandler(event) {
  console.log(event.target.getBoundingClientRect());
  //отступы
  console.log("X offset " + window.pageXOffset);
  console.log("Y offset " + window.pageYOffset);

  // куда смотрит
  console.log("clientWidth: " + document.documentElement.clientWidth);
  console.log("clientHeight: " + document.documentElement.clientHeight);

  const down = document.querySelector(".down");
  const rect = down.getBoundingClientRect();

  window.scrollTo({
    left: window.pageXOffset + rect.left,
    top: window.pageYOffset + rect.top,
    behavior: "smooth",
  });
}

generateBtn.addEventListener("click", generateHandler);
```