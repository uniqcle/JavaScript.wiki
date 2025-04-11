Декоратор свойства

```js
interface IUser {
  users: number;
  getUserDb(): number;
}

function Max(max: number) {
  return (target: Object, propertyKey: string | symbol) => {
    let value: number;

    const setter = function (newValue: number) {
      if (newValue > max) {
        console.log(`Нельзя установить значение больше ${max}`);
      } else {
        value = newValue;
      }
    };

    const getter = function () {
      return value;
    };

    Object.defineProperty(target, propertyKey, {
      set: setter,
      get: getter,
    });
  };
}

class UserService implements IUser {
  @Max(100)
  users: number;

  getUserDb(): number {
    throw new Error("Ошибка...");
  }
}

const userService = new UserService();

userService.users = 10;
console.log(userService.users); // 10

userService.users = 101;
console.log(userService.users); // Нельзя установить значение больше 100
```