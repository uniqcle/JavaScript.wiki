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


<details>
<summary> Chat </summary> 

```js
interface IUser {
  update(chat: IChat): void;
}

interface IChat {
  attach(user: IUser): void;
  detach(user: IUser): void;
  notify(): void;
  getLastMessage(): string;
}

class User implements IUser {
  constructor(private name: string) {}

  update(chat: IChat): void {
    console.log(`${this.name}: Новое сообщение ${chat.getLastMessage()}`);
  }
}

class Chat implements IChat {
  private users: IUser[] = [];
  private messages: string[] = [];

  addMessage(message: string) {
    this.messages.push(message);
    this.notify();
  }

  getLastMessage(): string {
    return this.messages[this.messages.length - 1];
  }

  attach(user: IUser): void {
    this.users.push(user);
  }

  detach(user: IUser): void {
    this.users = this.users.filter((u) => u !== user);
  }

  notify(): void {
    this.users.forEach((u) => u.update(this));
  }
}

const chat = new Chat();
const alice = new User("Alice");
const bob = new User("Bob");

chat.attach(alice);
chat.attach(bob);

chat.addMessage("Привет, все!");

chat.detach(bob);
chat.addMessage("Как дела?");
```

</details> 


<details>
<summary> EventEmitter в Node.js </summary> 

В Node.js часто используют ```EventEmitter``` — он работает по принципу Observer.

```js
import { EventEmitter } from 'events';

class OrderService extends EventEmitter {
  placeOrder(orderId: string) {
    console.log(`Заказ ${orderId} оформлен`);
    this.emit('orderPlaced', orderId);
  }
}

const service = new OrderService();

// Подписываемся
service.on('orderPlaced', (id: string) => {
  console.log(`[EmailService] Отправляем подтверждение по email для заказа ${id}`);
});

service.on('orderPlaced', (id: string) => {
  console.log(`[SMSService] Отправляем SMS для заказа ${id}`);
});

service.placeOrder("123");
// Заказ 123 оформлен
// [EmailService] Отправляем подтверждение по email для заказа 123
// [SMSService] Отправляем SMS для заказа 123
```

```EventEmitter``` — это реализация Observer в Node.js.

Метод ```emit()``` — уведомляет всех подписчиков.

Подписка происходит через ```on()```.

</details> 

