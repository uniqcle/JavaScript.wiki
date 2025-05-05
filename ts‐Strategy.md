**Паттерн Стратегия** (Strategy) — это поведенческий паттерн проектирования, который позволяет выбирать алгоритм выполнения задачи во время выполнения программы , а не жёстко прописывать его в коде. Это даёт возможность легко менять поведение объекта , не изменяя его реализацию.

```js
interface CalculationStrategy {
  calculate(a: number, b: number): number; 
}


class AddStrategy implements CalculationStrategy {
  calculate(a: number, b: number): number {
    return a + b; 
  }
}

class MultiplyStrategy implements CalculationStrategy {
  calculate(a: number, b: number): number {
    return a * b; 
  }
}

class Calculator {
  private strategy!: CalculationStrategy; 

  setStrategy(strategy: CalculationStrategy) {
    this.strategy = strategy; 
  }

  execute(a: number, b: number): number {
    return this.strategy.calculate(a, b);
  }
}

const calculator = new Calculator();
calculator.setStrategy(new AddStrategy()); 
console.log(calculator.execute(1, 2));


calculator.setStrategy(new MultiplyStrategy());
console.log(calculator.execute(1, 2));
```