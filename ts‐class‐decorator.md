```js
interface IUserService {
  users: number;
  getUsersDb(): number;
}

class UserService implements IUserService {
  users: number = 1000;

  getUsersDb(): number {
    return this.users;
  }
}


function nullUsers(obj: IUserService) {
  obj.users = 0; 
  return obj; 
}

console.log(new UserService().getUsersDb())
console.log(nullUsers(new UserService()).getUsersDb() )
```


> class decorator Car

```js
class Car {
  drive(): void {
     console.log('Машина едет')
   }
}
 

const myCar = new Car(); 

class FlyingCar{
  private car: Car; 

  constructor(car: Car) {
    this.car = car
  }

  drive() {
    this.car.drive(); 
  }

  fly(): void {
    console.log('Машина летит')
  }
}

const flyingCar = new FlyingCar(myCar)

flyingCar.drive(); 
flyingCar.fly(); 
```

> class decorator Coffee

```js
class Coffee {
  cost(): number {
    return 5; 
  }
}


class WithMilk {
  private coffee: Coffee;

  constructor(coffee: Coffee) {
    this.coffee = coffee; 
  }

  cost(): number {
    return this.coffee.cost() + 5
  }
}


class WithSure {
  private coffee: Coffee; 

  constructor(coffee: Coffee) {
    this.coffee = coffee; 
  }

  cost(): number {
    return this.coffee.cost() + 3
  }
}

const coffee = new Coffee(); 

const withMilk = new WithMilk(coffee); 
const withSure = new WithSure(withMilk);

console.log(withSure.cost()); 
``

> class decorator User

```js
class User {
  name: string; 

  constructor(name: string) {
    this.name = name
  }

  sayHello() {
    console.log(`Привет, я ${this.name}`)
  }
}


const user = new User('Андрей'); 
user.sayHello(); 


class AdminDecorator {
  private user: User; 

  constructor(user: User) {
    this.user = user; 
  }

  sayHello(): void {
    console.log('Я админ')
    this.user.sayHello()
  }
}


const admin = new AdminDecorator(user); 
admin.sayHello(); 
```

> class decorator LoggingMathUtils

```js
class MathUtils {
  add(a: number, b: number): number {
    return a + b;
  }
}


class LoggingMathUtils {
  private mathUtils: MathUtils; 

  constructor(mathUtils: MathUtils) {
    this.mathUtils = mathUtils; 
  }

  add(a: number, b: number) {
    console.log('Логгирование'); 
    const result = this.mathUtils.add(a, b); 
    console.log(result)
  }
}


const math = new MathUtils(); 
math.add(2, 5); 


const loggingMath = new LoggingMathUtils(math)
loggingMath.add(3, 7); 
```