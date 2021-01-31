### Own Prototypical Inheritance

```js
//Circle.prototype = Object.create( Object.prototype ); //Object base
Circle.prototype = Object.create( Shape.prototype ); 
```

<details>
<summary> Circle->Shape->Object </summary>

```js
function Shape(){

}

Shape.prototype.duplicate = function(){
    console.log('duplicate')
}

//Circle.prototype = Object.create( Object.prototype ); //Object base
Circle.prototype = Object.create( Shape.prototype ); 

function Circle(radius){
    this.radius = radius; 
}

Circle.prototype.draw = function(){
    console.log('draw')
}

 
const s = new Shape(); 
const c = new Circle(2); 
```

</details>
