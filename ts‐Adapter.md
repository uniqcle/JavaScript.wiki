Паттерн Adapter (Адаптер) — это структурный паттерн проектирования, который позволяет сделать интерфейсы совместимыми , даже если они изначально не предназначены для работы друг с другом. Адаптер "переводит" один интерфейс в другой, предоставляя единый API для взаимодействия.

В TypeScript адаптер часто используется для интеграции старых или сторонних библиотек с новым кодом, а также для преобразования данных между разными форматами.

### Преобразование JSON в объект

```js
const jsonData = {
  id: "1",
  full_name: "Алиса Петрова",
  email_address: "alice@example.com",
};


interface User {
  id: number; 
  name: string; 
  email: string; 
}

class UserAdapter {
  static adapt(data: any): User {
    return {
      id: parseInt(data.id, 10), 
      name: data.full_name.split(" ")[0],
      email: data.email_address
    }
  }
}

const user = UserAdapter.adapt(jsonData)

console.log(user)
```