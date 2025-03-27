```js
function sendRequest(url: string, data: any): void {
  console.log(`Отправляю даные ${url}: `, data)
}

// функция декоратор
function withJsonSerialization<F extends (url: string, data: any) => void>(fn: F): (url: string, data: any) => void {
  
  return function (url, data) {
    const serializeData = JSON.stringify(data); 
    

    return fn(url, serializeData)

  }
}


const sendJsonRequest = withJsonSerialization(sendRequest)
sendJsonRequest("api/", { key: "value" })
```