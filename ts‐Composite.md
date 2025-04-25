Паттерн Composite (Компоновщик) — это структурный паттерн проектирования, который позволяет сгруппировать множество объектов в древовидную структуру, а затем работать с ней так, как будто это единый объект.

```js
interface Graphic {
  move(x: number, y: number): void;
  draw(): void;
}

class Dot implements Graphic {
  constructor(private x: number, private y: number) {}

  move(x: number, y: number): void {
    this.x += x;
    this.y += y;
  }

  draw(): void {
    console.log(`Рисуем точку ${this.x}, ${this.y}`);
  }
}

class Circle implements Graphic {
  constructor(private x: number, private y: number, radius: number) {}

  move(x: number, y: number): void {
    this.x += x;
    this.y += y;
  }

  draw(): void {
    console.log(`Рисуем круг  ${this.x}, ${this.y}`);
  }
}

class CompositeGraphic implements Graphic {
  private children: Graphic[] = [];

  add(child: Graphic): void {
    this.children.push(child);
  }

  remove(child: Graphic): void {
    const index = this.children.indexOf(child);
    if (index !== 1) {
      this.children.splice(index, 1);
    }
  }

  move(x: number, y: number): void {
    for (const child of this.children) {
      child.move(x, y);
    }
  }

  draw(): void {
    for (const child of this.children) {
      child.draw();
    }
  }
}

const all = new CompositeGraphic();
all.add(new Dot(1, 2));
all.add(new Circle(5, 3, 10));

const subgroup = new CompositeGraphic();
subgroup.add(new Dot(4, 7));
subgroup.add(new Circle(10, 15, 5));

all.add(subgroup);

all.draw();
```

<details>
<summary> Система доставки (коробки с товарами) </summary> 

```js
interface Item {
  getPrice(): number;
}


// Листовой компонент - товар
class Product implements Item {
    constructor(private price: number) {}

    getPrice(): number {
        return this.price;
    }
}


// Составной компонент - коробка с товарами
class Box implements Item {
    private items: Item[] = [];

    add(item: Item): void {
        this.items.push(item);
    }

    remove(item: Item): void {
        const index = this.items.indexOf(item);
        if (index !== -1) {
            this.items.splice(index, 1);
        }
    }

    getPrice(): number {
        return this.items.reduce((sum, item) => sum + item.getPrice(), 0);
    }
}

// Использование
const smallBox = new Box();
smallBox.add(new Product(100));
smallBox.add(new Product(200));

const bigBox = new Box();
bigBox.add(new Product(500));
bigBox.add(smallBox);

console.log(`Общая стоимость: ${bigBox.getPrice()}`); // Выведет 800
```

</details>