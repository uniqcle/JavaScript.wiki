> фабричная ф-ия

```js
let Person = function (name, age, job) {
    this.name = name;
    this.age = age;
    this.job = job;
}

Person.prototype.calculateAge = function () {
    console.log(2022 - this.age)
}

let john = new Person('John', 22, 'programmer')
```

> через ```Object.create()```

```js
const protoPerson = {
    calculateAge: function () {
        console.log(2022 - this.age)
    }
}

const john = Object.create(protoPerson, {
    age: { value: 22 }
});
```


<details>
<summary> Некоторые примеры </summary>

```js
//объект прототипа
const employeeProto = {
    strah: true,
    raiseSalary(addition) {
        this.salary = this.salary + addition;
    }
}

function createEmployee(name, salary) {
    const res = { name, salary }
    //привязка объекта к прототипу
    Object.setPrototypeOf(res, employeeProto);
    return res;
}


const and = createEmployee('Andrey', 100)
const kir = createEmployee('Kirill', 200)
```

</details>
