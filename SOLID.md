### 1. Single Responsibility Principle

```js
// S Принцип единой ответственности
// Один класс должен делать что-то одно, но хорошо
// т.е то что относится только к нему
class Character {
  #inventory = [];
  #health = 100;

  pickItem(item) {
    this.#inventory.push(item);
    return this;
  }

  receiveDamage(damage) {
    this.#health -= damage;
  }
  // класс по работы с БД и сохранении должны быть разнесены
  // потому что у каждого должна быть 1 ответственность
  saveCharacter() {
    localStorage.setItem("char", this);
  }

  loadCharachter() {}
}

class DB {
  save(item) {
    localStorage.setItem();
  }

  load() {
    ///
  }
}
```

<details>
<summary>Single Responsibility Principle</summary>

```js
class News {
  constructor(title, text) {
    this.title = title
    this.text = text
    this.modified = false
  }

  update(text) {
    this.text = text
    this.modified = true
  }
}

class NewsPrinter {
  constructor(news) {
    this.news = news
  }

  html() {
    return `
      <div class="news">
        <h1>${this.news.title}</h1>
        <p>${this.news.text}</p>
      </div>
    `
  }

  json() {
    return JSON.stringify({
      title: this.news.title,
      text: this.news.text,
      modified: this.news.modified
    }, null, 2)
  }

  xml() {
    return `
      <news>
        <title>${this.news.title}</title>
        <text>${this.news.text}</text>
      </news>
    `
  }
}


const printer = new NewsPrinter(
  new News('Путин', 'Новая конституция')
)

console.log(printer.html())
console.log(printer.xml())
console.log(printer.json())
```

</details>

### 2. Open Close Principle

```js
// 2. Принцип открытости и закрытости
// Открыт для дополнения, но закрыт для модификации
// Т.е мы можем его расширить, но не путем изменения класса внутри
class Treasure {}

class Coin extends Treasure {
  value = 1;
}

class Crystal extends Treasure {
  value = 10;
}

class Brilliant extends Treasure {
  value = 20;
}

class Inventary {
  #score;
  //неправильно
  pick(treasure) {
    if (treasure instanceof Coin) {
    }
    if (treasure instanceof Crystal) {
    }
    //... нужно модиф-ть brilliant
  }
  // правильно
  pick(treasure) {
    this.#score += treasure.value;
  }
}
```

<details>
<summary> Пример с Shape  </summary> 

```js
class Shape {
  area() {
    throw new Error('Area method should be implemented')
  }
}

class Square extends Shape {
  constructor(size) {
    super()
    this.size = size
  }

  area() {
    return this.size ** 2
  }
}

class Circle extends Shape {
  constructor(radius) {
    super()
    this.radius = radius
  }

  area() {
    return (this.radius ** 2) * Math.PI
  }
}

class Rect extends Shape {
  constructor(width, height) {
    super()
    this.width = width
    this.height = height
  }

  area() {
    return this.width * this.height
  }
}

class Triangle extends Shape {
  constructor(a, b) {
    super()
    this.a = a
    this.b = b
  }

  area() {
    return (this.a * this.b) / 2
  }
}

class AreaCalculator {
  constructor(shapes = []) {
    this.shapes = shapes
  }

  sum() {
    return this.shapes.reduce((acc, shape) => {
      acc += shape.area()
      return acc
    }, 0)
  }
}


const calc = new AreaCalculator([
  new Square(10),
  new Circle(1),
  new Circle(5),
  new Rect(10, 20),
  new Triangle(10, 15)
])

console.log(calc.sum())
```

</details>

### 3. Liskov substitution principle

> Замена экземпляра класса на экземпляр совместимого класса-наследника не должна нарушать корректность работы программы. 

```js
//3. Принцип подстановки Барбары Лисков
// если сделали частный класс от общего, то
// можно заменять безболезненно на него
class User {
  role = "user";

  getRole() {
    return this.role;
  }
}

class Admin extends User {
  role = ["user", "admin"]; // нарушение
}

function logRole(user) {
  console.log("Role: " + user.getRole().toUpperCase());
}

logRole(new User());
logRole(new Admin());
```

<details>
<summary> пример с Person </summary>

```js
class Person {}

// промежуточный слой абстракции
class Member extends Person {
  access() {
    console.log(`pass through`);
  }
}
// промежуточный слой абстракции
class Guest extends Person {}

class Frontend extends Member {
  front() {}
}

class Backend extends Member {
  back() {}
}

class AnotherPerson extends Guest {
  access() {
    throw new Error(`У тебя нет доступа!`);
  }
}

function openDoor(person) {
  person.access();
}

openDoor(new Frontend());
openDoor(new Backend());
openDoor(new AnotherPerson());
```

</details>


<details>
<summary> Пример с Component </summary>

```js
class Component {}

class ComponentWithTemplate extends Component {
  render() {
    return `<div>Component</div>`;
  }
}

class HigherOrderComponent extends Component {}

class HeaderComponent extends ComponentWithTemplate {
  onInit() {}
}

class FooterComponent extends ComponentWithTemplate {
  afterInit() {}
}

class HOC extends HigherOrderComponent {
  render() {
    throw new Error("Render is impossible here");
  }
}

function renderComponent(component) {
  console.log(component.render());
}

renderComponent(new HeaderComponent());
renderComponent(new FooterComponent());
renderComponent(new HOC()); 
```

</details>

### 4. Interface segregation principle

```js
//4. Принцип разделения интерфейса
// Класс не должен зависеть от методов,
// кот. на практике ему никогда не нужны.
class Weapon {
  strike() {}
  shoot() {}
}

class Sword {
  strike() {}
  shoot() {}
}

class Rifle {
  strike() {}
  shoot() {}
}

// правильно
class Weapon {
  clearWeapon() {}
}

class Sword {
  strike() {}
}

class Rifle {
  shoot() {}
}
```

<details>
<summary> Animal </summary> 

```js
// class Animal {
//   constructor(name) {
//     this.name = name
//   }
//
//   walk() {
//     console.log(`${this.name} умеет ходить`)
//   }
//
//   swim() {
//     console.log(`${this.name} умеет плавать`)
//   }
//
//   fly() {
//     console.log(`${this.name} умеет летать`)
//   }
// }
//
// class Dog extends Animal {
//   fly() {
//     return null
//   }
// }
//
// class Eagle extends Animal {
//   swim() {
//     return null
//   }
// }
//
// class Whale extends Animal {
//   fly() {
//     return null
//   }
//
//   walk() {
//     return null
//   }
// }
//


class Animal {
  constructor(name) {
    this.name = name
  }
}

const swimmer = {
  swim() {
    console.log(`${this.name} умеет плавать`)
  }
}

const flier = {
  fly() {
    console.log(`${this.name} умеет летать`)
  }
}

const walker = {
  walk() {
    console.log(`${this.name} умеет ходить`)
  }
}

class Dog extends Animal {}
class Eagle extends Animal {}
class Whale extends Animal {}

Object.assign(Dog.prototype, swimmer, walker)
Object.assign(Eagle.prototype, flier, walker)
Object.assign(Whale.prototype, swimmer)

const dog = new Dog('Рэкс')
dog.walk()
dog.swim()

const eagle = new Eagle('Орел')
eagle.fly()
eagle.walk()

const whale = new Whale('Большой синий друг')
whale.swim()
```

</details>

### 5. Dependency inversion principle

```js
//5. Принцип инверсии зависимостей
// Должный зависеть от абстракций, а не от конкретных реализаций
class DB {
  save(items) {
    console.log(`Save DB: ${items}`);
  }
}

class MongoDB extends DB {
  save(items) {
    console.log(`Save to MongoDB: ${items}`);
  }
}

class ToDoList {
  items = [1, 2, 3];
  db;

  constructor(db) {
    this.db = db;
  }

  saveToDb() {
    this.db.save(this.items);
  }
}

const todoDB = new ToDoList(new DB());
todoDB.saveToDb();

const todoMongo = new ToDoList(new MongoDB());
todoMongo.saveToDb();
```

<details>
<summary> Fetch/LocalStorage </summary> 

```js
class Fetch {
  request(url) {
    // return fetch(url).then(r => r.json())
    return Promise.resolve('data from fetch')
  }
}

class LocalStorage {
  get() {
    const dataFromLocalStorage = 'data from local storage'
    return dataFromLocalStorage
  }
}

class FetchClient {
  constructor() {
    this.fetch = new Fetch()
  }

  clientGet() {
    return this.fetch.request('vk.com')
  }
}

class LocalStorageClient {
  constructor() {
    this.localStorage = new LocalStorage()
  }

  clientGet(key) {
    return this.localStorage.get(key)
  }
}


class Database {
  constructor(client) {
    this.client = client
  }

  getData(key) {
    return this.client.clientGet(key)
  }
}


const db = new Database(new LocalStorageClient())

console.log(db.getData('rand'))
```

</details> 