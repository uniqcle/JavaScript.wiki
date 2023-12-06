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

### Перемещение по DOM

```js
const generateBtn = document.querySelector("#generate");

console.log(rowBlock.childNodes); // все вложенные дочерние элементы
console.log(rowBlock.children); // только ноды типа элемент

console.log(rowBlock.parentNode); // непосредственного родителя
console.log(rowBlock.parentElement);
console.log(rowBlock.parentElement.children);
console.log(rowBlock.closest(".container")); // ближайшего родителя по определенному селектору

console.log(generateBtn.previousElementSibling);
console.log(generateBtn.previousSibling);

console.log(generateBtn.nextElementSibling);
console.log(generateBtn.nextSibling);
```