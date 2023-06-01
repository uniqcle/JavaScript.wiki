```js
class EventEmitter {
    constructor() {
        this.events = {}
    }

    emit(eventName, data) {
        const events = this.events[eventName];
        if (events) {
            events.forEach(fn => {
                fn.call(null, data)
            })
        }
    }

    subscribe(eventName, fn) {
        if (!this.events[eventName]) {
            this.events[eventName] = []
        }
        this.events[eventName].push(fn)

        return () => {
            this.events[eventName] = this.events[eventName].filter(eventFn => {
                return fn !== eventFn
            })
        }
    }
}

// {
//     'event-change': [ fn1, fn2, fn3 ]
// }

const input = document.querySelector('input[type="text"]')
const button = document.querySelector('button')
const output = document.querySelector('p')

let emitter = new EventEmitter();

//при срабатывании события name-change, выполняем ф-ию
const sub1 = emitter.subscribe('name-change', data => {
    output.innerHTML = `Your name is ${data}`
});

//при срабатывании события name-change, выполняем ф-ию
const sub2 = emitter.subscribe('name-change', () => {
    alert('test')
})

button.addEventListener('click', () => {
    // вызываем событие name-change и передает данные
    emitter.emit('name-change', input.value);
});

// отписываемся от 2-й ф-ии
sub2(); 
```