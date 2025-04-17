```js
// Интерфейс продукта
interface Product {
  use(): void;
}

// Конкретные реализации продуктов
class ConcreteProductA implements Product {
  use() {
    console.log("Using Product A");
  }
}

class ConcreteProductB implements Product {
  use() {
    console.log("Using Product B");
  }
}


abstract class Creator {
  abstract factoryMethod(): Product; 

  someOpeation() {
    const product = this.factoryMethod(); 
    product.use(); 
  }
}


class ConcreteCreatorA extends Creator {
  factoryMethod(): Product {
    return new ConcreteProductA(); 
  }
}

class ConcreteCreatorB extends Creator {
  factoryMethod(): Product {
    return new ConcreteProductB()
  }
}



const creatorA = new ConcreteCreatorA(); 
creatorA.someOpeation(); 

const creatorB = new ConcreteCreatorB(); 
creatorB.someOpeation(); 
```

