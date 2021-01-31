* Own Prototypical Inheritance
* Calling the Super Constructor
* Intermediate Function Inheritance
* Overwriting
* Composition

### Own Prototypical Inheritance

```js
//Circle.prototype = Object.create( Object.prototype ); //Object base
//Circle.prototype.constructor = Circle
//new Circle.prototype.constructor() = new Circle()
Circle.prototype = Object.create( Shape.prototype ); 
Circle.prototype.constructor = Circle; 
```

> Circle->Shape->Object  

```js
function Shape(){

}

Shape.prototype.duplicate = function(){
    console.log('duplicate')
}

Circle.prototype = Object.create( Shape.prototype ); 
Circle.prototype.constructor = Circle; 

function Circle(radius){
    this.radius = radius; 
}

Circle.prototype.draw = function(){
    console.log('draw')
}

 
const s = new Shape(); 
const c = new Circle(2); 
```


### Calling the Super Constructor

```js
function Shape(color){
    this.color = color; 
}

Shape.prototype.duplicate = function(){
    console.log('duplicate')
}

Circle.prototype = Object.create( Shape.prototype ); 
Circle.prototype.constructor = Circle; 


function Circle(radius, color){
    
    Shape.call(this, color); 
    this.radius = radius; 

}

Circle.prototype.draw = function(){
    console.log('draw')
}

const c = new Circle(5, 'black'); 
```

### Intermediate Function Inheritance 

```js
//expending objects
function expend(Child, Parent){
    Child.prototype = Object.create( Parent.prototype ); 
    Child.prototype.constructor = Circle; 
}

//Parent Object
function Shape(color){
    this.color = color; 
}

Shape.prototype.duplicate = function(){
    console.log('duplicate')
}

//Expending Circle to Shape
expend(Circle, Shape); 

//Child Object
function Circle(radius, color){
    Shape.call( this, color )
    this.radius = radius; 
}

Circle.prototype.draw = function(){
    console.log('draw')
}

const c = new Circle(5, 'black')


//Child Object 
function Square(size, color){
    Shape.call(this, color); 
    this.size = size; 
}

expend(Square, Shape); 

const s = new Square(4, 'green')
```

### Overwriting

```js
function expend(Child, Parent){
    Child.prototype = Object.create( Parent.prototype ); 
    Child.prototype.constructor = Child; 
}

function Shape(color){
    this.color = color; 
}

Shape.prototype.duplicate = function(){
    console.log('duplicate shape')
}; 


function Circle(radius, color){
    this.radius = radius;

    Shape.call(this, color); 
}

Circle.prototype.draw = function(){
    console.log('draw')
}

expend(Circle, Shape); //first, circle inherites from shape

Circle.prototype.duplicate = function(){  //then, overwrite
    Shape.prototype.duplicate.call(this); //if wanna inherites code from shape...
    console.log('duplicate circle')
}


const c = new Circle(5, 'black')
```
