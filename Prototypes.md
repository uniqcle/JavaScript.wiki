```js

// Прототипы
//фабричная ф-я
function createEmployee(name, salary) {
    const res = { name, salary }
    //привязка объекта к прототипу
    Object.setPrototypeOf(res, employeeProto);
    return res;
}
//объект прототипа
const employeeProto = {
    strah: true,
    raiseSalary(addition) {
        this.salary = this.salary + addition;
    }
}

const and = createEmployee('Andrey', 100)
const kir = createEmployee('Kirill', 200)
```

```js
//Конструкторы
// new Добавляет внутренний слот [[Prototype]].
// В этот слот записывается объект Employee.prototype, прикрепленный к ф-ии конструктор
function Employee(name, salary){
    this.name=name; 
    this.salary=salary; 
}

new Employee('Alex', 38)

Employee.prototype.raise=function(add){
    this.salary += add; 
}
```