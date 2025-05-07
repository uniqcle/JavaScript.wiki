```js
interface Observer {
  update(subject: Subject): void;
}

interface Subject {
  getState(): number; 
  attach(observer: Observer): void;
  detach(observer: Observer): void;
  notify(): void;
}

class ConcreteObserverA implements Observer {
  update(subject: Subject) {
    console.log("ConcreteObserverA: Получено обновление");
  }
}

class ConcreteObserverB implements Observer {
  update(subject: Subject) {
     console.log(`ConcreteObserverB: Новое состояние — ${subject.getState()}`);
  }
}

class ConcreteSubject implements Subject {
  private observers: Observer[] = [];
  private state: number = 0;

  getState(): number {
    return this.state;
  }

  setState(newState: number): void {
    this.state = newState;
    this.notify();
  }

  attach(observer: Observer) {
    this.observers.push(observer);
  }

  detach(observer: Observer) {
    return (this.observers = this.observers.filter((ob) => ob !== observer));
  }

  notify() {
    for (const observer of this.observers) {
      observer.update(this);
    }
  }
}

const subject = new ConcreteSubject();
const observerA = new ConcreteObserverA();

subject.attach(observerA);
subject.setState(10);
console.log(subject.getState());

subject.setState(20);
console.log(subject.getState());
```

