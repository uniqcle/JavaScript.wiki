
### Синхронный и Асинхронный код

> ```Асинхронная задача``` - это задача, которая не понятно когда будет выполнена. Через 1сек, через 1час или же вообще не выполнена. 

<details>
<summary>Обозначение проблемы</summary>

```js
// Есть три функции. Каждая из которых выполняет определенные действия.
// Выводит информацию в консоль.

function functionFirst() {
    console.log("functionFirst");
}

function functionSecond() {
    console.log("functionSecond");
}

function functionThird() {
    console.log("functionThird");
}

// Запустим все три функции по очереди

functionFirst();
functionSecond();
functionThird();

// В консоли увидим поочередный вывод
// functionFirst
// functionSecond
// functionThird
```

</details>


<details>
<summary>Добавим задержку</summary>

```js
function functionFirst() {
    console.log("functionFirst");
}

function functionSecond(){
    setTimeout(function(){
        console.log("functionSecond");
    }, 1000);
}

function functionThird() {
    console.log("functionThird");
}

functionFirst();
functionSecond();
functionThird();

// В консоли увидим поочередный вывод
// functionFirst
// functionThird
// functionSecond
```

</details>


<details>
<summary>Ко всем функциям</summary>

```js
function functionFirst() {
    setTimeout(function () {
        console.log("functionFirst");
    }, 1500);
}

function functionSecond() {
    setTimeout(function () {
        console.log("functionSecond");
    }, 1000);
}

function functionThird() {
    setTimeout(function () {
        console.log("functionThird");
    }, 500);
}

functionFirst();
functionSecond();
functionThird();

// В консоли увидим поочередный вывод
// functionThird
// functionSecond
// functionFirst
```

</details>


<details>
<summary>Решение задачи на callback функциях</summary>

```js
function functionFirst(callback) {
    setTimeout(function () {
        console.log('functionFirst')
        callback();
    }, 1500)
}

function functionSecond(callback) {
    setTimeout(function () {
        console.log('functionSecond')
        callback()
    }, 1000)
}

function functionThird(callback) {
    setTimeout(function () {
        console.log('functionThird')
        callback()
    }, 500)
}

functionFirst(function () {
    console.log('callback from functionFirst')

    functionSecond(function () {
        console.log('callback from functionSecond')

        functionThird(function () {
            console.log('callback from functionThird')
        })
    })
})
// functionFirst
// callback from functionFirst
// functionSecond
// callback from functionSecond
// functionThird
// callback from functionThird
```

</details>



### Промисы ```new Promise()```

```
Промис это объект, обертка для функции с асинхронным кодом. Данный объект выполняет переданный в него код,
и после выполнения запускает нужную функцию, при успехе - что делать дальше если все сработало как надо
или при ошибке - что делать в случае ошибки
```

<details>
<summary> Пример 1. Создаем объект с промисом (на примере объекта) </summary> 

```js
// Пример 1. Создаем объект с промисом (на примере объекта)
const functionFirstObject = new Promise(function (resolve, reject) {
    setTimeout(function () {
        console.log('functionFirstObject')
        const result = false;

        if (result) {
            resolve(777); // вычисленные данные
        } else {
            reject(404); // данные об ошибке
        }
    }, 1500);
}).then(function (data) {
    console.log('Success! Second step' + data) // Success! Second step777
}).catch(function (error) {
    console.log('Error function' + error) // Error function404
});

// или так 
functionFirstObject.then(function (data) {
    console.log('Success! Second step' + data) // Success! Second step777
}).catch(function (error) {
    console.log('Error function' + error) // Error function404
});
```

</details>

<details> 
<summary> Пример 2. Функция которая возвращает промис (на примере ф-ии) </summary>

```js
// Пример 2. Функция которая возвращает промис 
// (на примере ф-ии)
function functionFirst() {

    return new Promise(function (resolve, reject) {
        console.log('functionFirst')
        
        setTimeout(function () {
            
            const result = true;
            if (result) {
                resolve(888);
            } else {
                reject(405);
            }
        }, 1000)
    })
}

functionFirst().then(function (data) {
    console.log('next function' + data)
}).catch(function (data) {
    console.log('next error' + data)
})
```

</details> 
 
<details>
<summary>Решение задачи на промисах</summary>

```js
function functionFirst() {
    return new Promise(function (resolve, reject) {
        setTimeout(function () {
            console.log('functionFirst')

            const result = true;
            if (result) {
                resolve();
            } else {
                reject('first');
            }
        }, 1500)
    })
}

function functionSecond() {
    return new Promise(function (resolve, reject) {
        setTimeout(function () {
            console.log('functionSecond' + arguments.callee.name)

            const result = false;
            if (result) {
                resolve();
            } else {
                reject('second');
            }
        }, 1000)
    })
}

function functionThird() {
    return new Promise(function (resolve, reject) {
        setTimeout(() => {
            console.log('functionThird')

            const result = true;
            if (result) {
                resolve();
            } else {
                reject('third');
            }
        }, 500)
    })
}

functionFirst().then(() => {
    return functionSecond();
}).then(() => {
    return functionThird();
}).then(() => {
    console.log('next code...')
}).catch((nameFunction) => {
    console.log('Error in ' + nameFunction)
})
```

</details>

<details>
<summary>Загрузка картинок по очереди</summary>

```js
const url1 = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS5IXAQ_uAcTwQyKvuO9aTZ33CtSdcZpM2wHQ&usqp=CAU"; 
const url2 = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQDMgu9po6syyE-XMjUSZro6T_urhIFgiGMfQ&usqp=CAU"; 
const url3 = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ3oRdNUQMK78McuLBOfXQoI9qxjx3QPby2lA&usqp=CAU"; 

// const img = new Image(); 
// img.height = 200; 
// img.src = url1; 

// img.addEventListener('load', function(){
//     const img2 = new Image(); 
//     img2.height = 200; 
//     img2.src = url2; 

//     document.body.append(img2);

//     img2.addEventListener('load', function(){
//         const img3 = new Image(); 
//         img3.height = 200; 
//         img3.src = url3; 
    
//         document.body.append(img3);

//         img3.addEventListener('load', ()=> {
//             console.log('Все картинки загружены')
//         }); 
    
//     }); 

// }); 

// document.body.append(img); 

function loadImage(url){
    return new Promise((resolve, reject) => {
        const img = new Image(); 
        img.src = url; 
        img.height = 200; 
        document.body.append(img); 

        img.addEventListener('load', () => {
            resolve(); 
        }); 
        img.addEventListener('error', () => {
            reject(); 
        }); 
 
    }); 
}

loadImage(url1)
    .then(() => {
        console.log('pic 1 is loaded')
    })
    .then(()=>{ 
        loadImage(url2); 
        console.log('pic 2 is loaded')
    })
    .then( ()=> {
        loadImage(url3); 
        console.log('pic 3 is loaded')
    }); 
```

</details>

<details>
<summary>пример кода на промисах</summary>

```js
// Через переменную окружения передать строку, записать в файл
// прочитать файл, посчитать кол-во слов в файле и записатьих в новый файл
// count.txt, затем удалить первый файл. 

const writeFileAsync = async (path, data) => {
    return new Promise((res, rej) => fs.writeFile(path, data, err => {
        if (err) return res(err.message);
        res();
    }));
}

const readFileAsync = async (path) => {
    return new Promise((res, rej) => fs.readFile(pathFile, { encoding: 'utf-8' }, (err, data) => {
        if (err) return rej(err.message)
        res(data)
    }));
}

const deleteFileAsync = async (path) => {
    return new Promise((res, rej) => fs.rm(path, err => {
        if (err) return rej(err.message)
        res('File is deleted...')
    }));
}

const text = process.env.TEXT || 'test asfsad fasdfsadf afsdfasf';

writeFileAsync(pathFile, text)
    .then(() => readFileAsync(pathFile))
    .then((data) => data.split(' ').length)
    .then(count => writeFileAsync(path.resolve(__dirname, 'fs_count.txt'), `Кол-во слов ${count}`))
    .then(() => deleteFileAsync(pathFile))
    .then(data => console.log(data))
```

</details> 


### Асинхронные функции ```async```/```await```

<details> 
<summary> async/await с возвратом промиса </summary> 

```js
function functionFirst() {
    return new Promise(function (resolve, reject) {
        setTimeout(function () {
            console.log('functionFirst')

            const result = true;
            if (result) {
                resolve();
            } else {
                reject('first');
            }
        }, 1500)
    })
}

function functionSecond() {
    return new Promise(function (resolve, reject) {
        setTimeout(function () {
            console.log('functionSecond' + arguments.callee.name)

            const result = true;
            if (result) {
                resolve();
            } else {
                reject('second');
            }
        }, 1000)
    })
}

function functionThird() {
    return new Promise(function (resolve, reject) {
        setTimeout(() => {
            console.log('functionThird')

            const result = true;
            if (result) {
                resolve();
            } else {
                reject('third');
            }
        }, 500)
    })
}

/*
functionFirst().then(() => {
    return functionSecond();
}).then(() => {
    return functionThird();
}).then(() => {
    console.log('next code...')
}).catch((nameFunction) => {
    console.log('Error in ' + nameFunction)
})
*/

// аналог запуска через then
async function codeRun() {
    await functionFirst(); // запускаем промисы. Дождаться последовательно
    await functionSecond();
    await functionThird();

    // если нужно что-то вернуть
    return 'some value'
}

codeRun()

//asyc ф-ия возвращает промис
// с передачей параметров
codeRun().then((someValue) => {
    console.log('next code after async ' + someValue)
});
```

</details> 

<details>
<summary>Передача результата внутри async функции</summary>

```js
// результаты передаем в resolve()
function functionFirst() {
    return new Promise(function (resolve, reject) {
        setTimeout(function () {
            console.log('functionFirst')

            const result = 100;
            if (result) {
                resolve(100);
            } else {
                reject('first');
            }
        }, 1500)
    })
}

function functionSecond(value) {
    return new Promise(function (resolve, reject) {
        setTimeout(function () {
            console.log('functionSecond' + arguments.callee.name)

            const result = value + 100;
            if (result) {
                resolve(result);
            } else {
                reject('second');
            }
        }, 1000)
    })
}

function functionThird(value) {
    return new Promise(function (resolve, reject) {
        setTimeout(() => {
            console.log('functionThird')

            const result = value + 100;
            if (result) {
                resolve(result);
            } else {
                reject('third');
            }
        }, 500)
    })
}

/*
functionFirst().then(() => {
    return functionSecond();
}).then(() => {
    return functionThird();
}).then(() => {
    console.log('next code...')
}).catch((nameFunction) => {
    console.log('Error in ' + nameFunction)
})
*/

// аналог запуска через then
async function codeRun() {
    const res100 = await functionFirst(); // запускаем промисы. Дождаться последовательно
    const res200 = await functionSecond(res100);
    const res300 = await functionThird(res200);

    // если нужно что-то вернуть
    return res300
}

codeRun()

//asyc ф-ия возвращает промис
// с передачей параметров
codeRun().then((result) => {
    console.log('next code after async ' + result) // 300
});
```

</details>

<details>
<summary>Обработка ошибок внутри async функции</summary>

```js
// Обработка ошибок внутри async функции
function functionFirst() {
    return new Promise(function (resolve, reject) {
        setTimeout(function () {
            console.log('functionFirst')

            const result = true;
            if (result) {
                resolve();
            } else {
                reject('error from first function');
            }
        }, 1500)
    })
}

function functionSecond(value) {
    return new Promise(function (resolve, reject) {
        setTimeout(function () {
            console.log('functionSecond')

            const result = false
            if (result) {
                resolve();
            } else {
                reject('error from second function');
            }
        }, 1000)
    })
}

function functionThird(value) {
    return new Promise(function (resolve, reject) {
        setTimeout(() => {
            console.log('functionThird')

            const result = true
            if (result) {
                resolve();
            } else {
                reject('error from third function');
            }
        }, 500)
    })
}

// аналог запуска через then
async function codeRun() {

    try {
        await functionFirst();
        await functionSecond();
        await functionThird();
    } catch (err) {
        console.log('error from ' + err)
    }
}

codeRun().then(() => {
    console.log('next code after async ')
});

// functionFirst
// functionSecond
// error from error from second function
// next code after async ok
```

</details>

### ```fetch```

```js
// get запросы через fetch
fetch('https://www.cbr-xml-daily.ru/daily_json.js') // возвращает промис
.then((result) => {
    return result.json() // распарсиваем в json. Возвращает промис
})
.then((jsonData) => {
    console.log(jsonData) //js объект с данными из json
    console.log(`Текущий курс ${jsonData.Valute.USD.Value}`)
})
.catch(function(err){
    console.log('ошибка ' + err)
})
```

```js
// post запросы через fetch
async function login() {
  const response = await fetch("https://dummyjson.com/auth/login", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      username: "kminchelle",
      password: "0lelplR",
    }),
  });

  const login = await response.json();
  console.log(login);
}

login();
```


<details>
<summary>fetch через then</summary>

```js
// Ajax запросы через Fetch. Обернем это в функцию
function getCurrencyValue(code, name) {

    fetch('https://www.cbr-xml-daily.ru/daily_json.js') // возвращает промис
    .then((result) => {
        return result.json() // возвращает промис
    })
    .then((jsonData) => {
        const today = jsonData.Valute[code].Value
        const yesterday = jsonData.Valute[code].Previous;

        console.log(`Текущий курс ${name} к рублю ${today}`)

        if (today > yesterday) {
            console.log('Наблюдается повышение')
        } else if (today < yesterday) {
            console.log('Наблюдается понижение')
        } else {
            console.log('Стабильность')
        }
    })
    .catch(function (err) {
        console.log('ошибка ' + err)
    })
}

getCurrencyValue('USD', 'доллар')
getCurrencyValue('EUR', 'евро')
```

</details>

<details>
<summary>fetch через async await</summary>

```js
async function getCurrencyValue(code, name) {
    let promiseResult, jsonObject

    try {
        promiseResult = await fetch('https://www.cbr-xml-daily.ru/daily_json.js')
        jsonObject = await promiseResult.json();

    } catch (e) {
        console.log('ошибка получения данных')
    }

    const today = jsonObject.Valute[code].Value
    const yesterday = jsonObject.Valute[code].Previous;

    console.log(`Текущий курс ${name} к рублю ${today}`)

    if (today > yesterday) {
        console.log('Наблюдается повышение')
    } else if (today < yesterday) {
        console.log('Наблюдается понижение')
    } else {
        console.log('Стабильность')
    }

}

getCurrencyValue('USD', 'доллар')
getCurrencyValue('EUR', 'евро')
```

</details>

<details>
<summary> fetch with promise </summary>

```js
const delay = ms => {
    return new Promise( r => setTimeout( () => r(), ms)); 
}

const url = 'https://jsonplaceholder.typicode.com/todos/'; 

function fetchTodo(){
    console.log('Fetch todo started...')
   return delay(2000)
        .then( () => {
           return fetch(url)
         })
        .then(response => response.json()) 
}

fetchTodo()
    .then( data => { console.log('Data: ',  data )} )
    .catch( e => console.error(e) ); 
```

</details>

<details>
<summary> fetch with async/await </summary>

```js
const delay = (ms) => {
    return new Promise((res) => setTimeout(() => {
        data = 'data'; 
        res(data); 
    }, ms) ); 
}

const url = 'https://jsonplaceholder.typicode.com/todos/'; 

async function fetchAsyncTodo(){
    console.log('Fetch started...')
    try {
        await delay(2000);
        const response = await fetch(url);
        const data = await response.json(); 
        console.log('Data: ', data)
    } catch(error) {
        console.error(error)
    }
}

fetchAsyncTodo(); 
```

</details>

###  обработка ошибок

<details> 
<summary> fetch через then </summary> 

> через then. смотрим ```result.ok```

```js
fetch('https://jsonplaceholder.typicode.com/posts')
.then((result) => {
    if (result.ok) {
        return result.json();
    } else {
        return 'error fetch'
    }

})
.then(data => console.log(data))
.catch(error => console.log(error))
```

> через then. 

```js
fetch('https://jsonplaceholder.typicode.com/posts')
.then(result => {
    if (!result.ok) {
        throw new Error('Ответ сети был не ок')
    }
    return result.json();
})
.then(data => {
    console.log(data)
})
.catch(error => console.log(error))
```
 

</details> 

<details>
<summary> fetch через async await </summary> 

```js
const getCoordinate = async () => {
  return new Promise((resolve, reject) => {
    navigator.geolocation.getCurrentPosition(
      ({ coords }) => {
        resolve({
          latitude: coords.latitude,
          longitude: coords.longitude,
        });
      },

      (err) => {
        reject(err);
      }
    );
  });
};

async function whichCity({ lat, long }) {
  const response = await fetch(
    `https://api.bigdatacloud.net/data/reverse-geocode-client?latitude=${lat}&longitude=${long}`
  );
  if (!response.ok) {
    throw new Error("Ошибка получения данных");
  }
  const data = await response.json();
  console.log(data);
}

async function getMyCity() {
  try {
    const { latitude, longitude } = await getCoordinate();
    const { city } = await whichCity(latitude, longitude);
    console.log(city);
  } catch (e) {}
}

getMyCity();
```

</details> 

### Последовательное выполнение 

```js
const getProducts = async () => {
  try {
    const response = await fetch("https://dummyjson.com/products/");
    const { products } = await response.json();
    return products;
  } catch (e) {
    console.log(e);
    throw e; // перебрасываем в catch
  }
};
// Вар. 1 не очень хорошая практика
// лучше не миксовать
console.log("step 1");

getProducts()
  .then((products) => {
    console.log(products);
    console.log("step 2");
  })
  .catch((error) => console.error(error))
  .finally(() => {
    console.log("step 3");
  });

//Вар. 2 через анонимную самовызывающ. ф-ию
(async () => {
  console.log("step 1");
  const products = await getProducts();
  console.log(products);
  console.log("step 2");
})();
```

### Параллельное выполнение ```promise.all```

```js
const getProducts = async () => {
  try {
    const response = await fetch("https://dummyjson.com/products/");
    const { products } = await response.json();
    return products;
  } catch (e) {
    console.log(e);
    throw e;
  }
};

async function getProductById(id) {
  const response = await fetch("https://dummyjson.com/products/" + id);
  return await response.json();
}

async function init() {
  const products = await getProducts();
  //последовательное выполнение запросов
  for (let product of products) {
    const res = await getProductById(product.id);
    console.log(res);
  }

  //Запараллелить несколько запросов. Принимает массив проимисов,
  // кот. хотим запустить параллельно
  // all вернется, когда все resolve
  const res = await Promise.all([
    getProductById(1),
    getProductById(2),
    getProductById(3),
  ]);
  console.log(res);

  //через map
  const resMap = await Promise.all(
    products.map((product) => getProductById(product.id))
  );
  console.log(resMap);
}

init();
```

### Другие комбинации promise

```js
async function getProductById(id) {
  const response = await fetch("https://dummyjson.com/products/" + id);
  return await response.json();
}

async function getProductByIdError(id) {
  const response = await fetch("https://dummyjsons.com/products/" + id);
  return await response.json();
}

async function init() {
  // вернет если все хорошо
  const productsAll = await Promise.all([getProductById(1), getProductById(2)]);

  // вернет в любом случае, даже если один упадет
  //+ есть доп. вложенность status, value
  const productsSettled = await Promise.allSettled([
    getProductById(1),
    getProductByIdError(2),
  ]);
  console.log(productsSettled);

  //гонка между результатами, кто первым придет
  //возвращается 1й самый быстрый
  const productsRaсe = await Promise.race([
    getProductById(1),
    getProductById(2),
  ]);
  console.log(productsRaсe);
}

init();
```

<details>
<summary> random generate promiseAll </summary> 

```js
const btnGenerate = document.querySelector("#generate");
const cards = document.querySelector("#cards");

async function getActive() {
  try {
    const response = await fetch("https://www.boredapi.com/api/activity");
    const active = await response.json();
    return active;
  } catch (e) {
    throw new Error(e.message);
  }
}

async function getActivities() {
  try {
    const res = await Promise.allSettled([
      getActive(),
      getActive(),
      getActive(),
    ]);
    return res;
  } catch (e) {
    throw new Error(e.message);
  }
}

async function showActivities() {
  const activities = await getActivities();
  const cardsHtml = activities.map((active) => {
    return `<div class="card" id="${active.key}">` + active.activity + `</div>`;
  });
  console.log(cardsHtml);

  cards.insertAdjacentHTML("beforeend", cardsHtml);
}

function generateActivity() {
  showActivities();
  console.log("generate...");
}

btnGenerate.addEventListener("click", generateActivity);
```

</details>

### Samurai 

```js
const http = require("http");
var path = require("path");
var fs = require("fs");

let requestCounter = 0;
let data;

const delay = (ms) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve();
    }, ms);
  });
};

const readFile = (path) => {
  return new Promise((resolve, reject) => {
    fs.readFile(path, (err, data) => {
      if (err) reject(err);
      else resolve(data);
    });
  });
};

const server = http.createServer(async (req, res) => {
  requestCounter++;

  switch (req.url) {
    case "/student":
      res.write("Student ");
      break;
    case "/course":
      res.write("Courses ");
      res.end();
      break;

    case "/favicon.ico":
      const filePath = path.join(__dirname, "favicon.ico"); // Укажите путь к вашему favicon.ico

      // Читаем файл и отправляем его как ответ
      fs.readFile(filePath, (err, data) => {
        if (err) {
          console.error("Ошибка при чтении файла favicon.ico:", err);
          res.writeHead(404); // Файл не найден
          res.end();
          return;
        }

        res.writeHead(200, { "Content-Type": "image/x-icon" }); // Устанавливаем правильный тип контента
      });

      break;

    case "/":
      try {
        const data = await readFile("pages/home.html");
        res.write(data);
        res.end();
      } catch (error) {
        res.write("something wrong");
        res.end();
      }

      break;

    case "/about":
      await delay(3000);

      res.write("ABOUT...");
      res.end();

      break;

    default:
      res.write("404 not found");
      res.end();
  }
});

server.listen(3003);
```