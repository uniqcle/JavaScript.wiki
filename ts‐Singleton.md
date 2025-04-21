Паттерн Singleton (Одиночка) — это порождающий паттерн проектирования, который гарантирует, что у класса есть только один экземпляр, и предоставляет глобальную точку доступа к этому экземпляру. Этот паттерн часто используется, когда необходимо контролировать доступ к какому-либо ресурсу, например, базе данных, конфигурации приложения или логгеру.

```js
class Singleton {
  private static instance: Singleton; 

  private constructor() {
    console.log('Singleton instance created')
  }

  public static getInstance(): Singleton {
    if (!Singleton.instance) {
      Singleton.instance = new Singleton(); 
    }
    return Singleton.instance
  }

  public someMethod() {
    console.log('some method of singleton')
  }
}

const instance1 = Singleton.getInstance(); 
instance1.someMethod(); 

const instance2 = Singleton.getInstance(); 

console.log(instance1 === instance2); 
```

<details>
<summary> Singleton с использованием Immediately Invoked Function Expression (IIFE) </summary>

Можно использовать IIFE для создания единственного экземпляра без явного класса.

```js
const Singleton = (() => {

  let instance: any; 

  function createInstance() {
    const object = { name: "Singleton object" }
    console.log("Singleton instance created")
    return object; 
  }

  return {
    getInstance: () => {
      if (!instance) {
        instance = createInstance(); 
      }
      return instance; 
    }
  }

})()

const instance1 = Singleton.getInstance(); 
const instance2 = Singleton.getInstance(); 

console.log(instance1)
```

</details>



